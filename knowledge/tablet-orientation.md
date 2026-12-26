# Orientation: TouchPad (Topaz) vs TouchPad Go (Opal)

Both tablets report a 1024×768 screen, but their **natural way up differs by a quarter turn**. The 9.7″ TouchPad (`topaz`) is portrait-native; the 7″ TouchPad Go (`opal`) is landscape-native. Code calibrated on one is 90° out on the other. It is not a sign flip, so negating an axis does not fix it.

> **Source:** measured on real hardware (both tablets, on HP webOS 3.0.5, LunaCE and webOS CE builds) while porting PDK and web/Enyo apps. Anything not measured is marked as such.

**Who needs this page:**

| Your app | What to do |
|----------|------------|
| Enyo/Mojo, rotates freely | Nothing device-specific. The OS turns the window; reflow by its shape (below). |
| Enyo/web, locked to landscape | The orientation *name* for landscape differs per tablet. See "Web and Enyo apps". |
| PDK, full screen | The OS never turns the picture; you do, with a per-device sensor offset. See "PDK apps". |

---

## Telling the tablets apart

| Signal | TouchPad | TouchPad Go | Use it? |
|--------|----------|-------------|---------|
| `PDL_GetHardwareID()` | 601 (`HARDWARE_TOUCHPAD`) | 701 (`HARDWARE_TOUCHPAD_GO`) | **Yes, in PDK apps** |
| `PalmSystem.deviceInfo` → `modelName` | `TouchPad` | `TouchPad Go` | **Yes, in web apps** (`deviceInfo` is a JSON *string*: parse it) |
| `/proc/cpuinfo` `Hardware` | `TENDERLOIN` | `SHORTLOIN` | Shell checks |
| `/etc/palm-build-info` `BUILDNAME` | contains `Topaz` | `Nova-ATT-Topaz` on 3.0.5; `Nova-HP-Opal` on webOS CE 3.2.0+ | **No.** A Go on 3.0.5 says Topaz |
| Screen size, `deviceInfo.screenWidth/Height` | 1024×768 | 1024×768 | **No**, identical |
| User agent | `TouchPad/1.0` | `TouchPad/1.0` | **No**, identical |

---

## PDK apps

A full-screen PDK app always gets the panel in landscape, 1024×768, on both tablets. To follow the device, read PDL's orientation sensor, draw turned, and map touches back.

`PDL_SENSOR_ORIENTATION_NORMAL` means "natural way up", so it needs a per-device offset. Count in clockwise quarter turns from the panel's landscape:

| Sensor value | TouchPad (offset 1) | TouchPad Go (offset 0) |
|--------------|:---:|:---:|
| `NORMAL` (3) | 1 | 0 |
| `LEFT_SIDE_DOWN` (5) | 2 | 1 |
| `UP_SIDE_DOWN` (4) | 3 | 2 |
| `RIGHT_SIDE_DOWN` (6) | 0 | 3 |

Turns 0 and 2 are landscape; 1 and 3 are portrait. The enum values are not in rotation order, so don't do arithmetic on them.

```c
#include <string.h>
#include <PDL.h>
#include <PDL_Sensors.h>

static int sensor_offset;   /* quarter turns, per device */
static int turn;            /* how the picture is drawn now, 0..3 clockwise */

void orientation_init(void)     /* after PDL_Init */
{
    sensor_offset = PDL_GetHardwareID() == HARDWARE_TOUCHPAD ? 1 : 0;
    PDL_EnableSensor(PDL_SENSOR_ORIENTATION, PDL_TRUE);
}

/* -1: lying flat or unknown, so keep the current turn */
static int turn_for(int sensor, int offset)
{
    switch (sensor) {
    case PDL_SENSOR_ORIENTATION_NORMAL:          return offset & 3;
    case PDL_SENSOR_ORIENTATION_LEFT_SIDE_DOWN:  return (offset + 1) & 3;
    case PDL_SENSOR_ORIENTATION_UP_SIDE_DOWN:    return (offset + 2) & 3;
    case PDL_SENSOR_ORIENTATION_RIGHT_SIDE_DOWN: return (offset + 3) & 3;
    default:                                     return -1;
    }
}

void orientation_poll(int fingers_down)     /* once per frame */
{
    static int want;
    PDL_SensorEvent e;
    int i;

    memset(&e, 0, sizeof e);
    for (i = 0; i < 8 && PDL_PollSensor(PDL_SENSOR_ORIENTATION, &e) == PDL_NOERROR
                      && e.type == PDL_SENSOR_ORIENTATION; i++) {
        int t = turn_for(e.orientation.orientation, sensor_offset);
        if (t >= 0)
            want = t;
    }
    if (want == turn || fingers_down)
        return;
    turn = want;
    /* Turns the system keyboard and banners. PDL counts the other way round. */
    PDL_SetOrientation((PDL_Orientation)((4 - turn) & 3));
}

/* Touches arrive in panel coordinates; w and h are the panel's (1024, 768). */
void panel_to_screen(int turn, int w, int h, int *x, int *y)
{
    int px = *x, py = *y;
    switch (turn & 3) {
    case 1: *x = py;         *y = w - 1 - px; break;
    case 2: *x = w - 1 - px; *y = h - 1 - py; break;
    case 3: *x = h - 1 - py; *y = px;         break;
    }
}
```

### Gotchas

- **`PDL_SetOrientation` does not turn your picture.** It only tells the system how you are drawing, for its keyboard and banners. It counts the opposite way, hence `(4 - turn) & 3`. Passing `turn` itself puts the keyboard upside down in portrait only, which is easy to miss.
- **`PDL_SetOrientation` briefly takes focus from the card.** The app gets a focus-lost event and then focus again. Don't save and quit, or pause, immediately on focus loss; wait (1.5 s works).
- **Events only arrive on a change**, so keep draining them even while you are ignoring rotation.
- **Never turn with a finger down**: the drag would change coordinate systems halfway.
- **For a landscape-only game that flips 180°**, act only on turns 0 and 2, and require the new value to hold for about a quarter second. Turning the tablet passes through the other orientations.
- **`glScissor` and `glViewport` take panel coordinates.** Swapping x and y is not enough for a quarter turn; one axis must also be mirrored, or partial clips land at the opposite end.
- **Raw accelerometer axes have the same problem.** A flip test based on the sign of x, calibrated on a Go, was wrong on the TouchPad. Prefer the orientation sensor.
- If the app must also load on an older `libpdl`, look the sensor calls up with `dlsym` rather than linking them.

---

## Web and Enyo apps

### Reflowing: use the window's shape

```javascript
var landscape = window.innerWidth > window.innerHeight;
```

This holds on both tablets. Don't infer the shape from `window.orientation`: it is an angle from some natural way up, which differs between the tablets, and what it reports on a Go has not been measured.

### Locking to landscape

A hard-coded `setWindowOrientation("right")` (Enyo: `enyo.setAllowedOrientation("right")`) is landscape on a TouchPad but **turns the app to portrait on a Go**, where landscape is `"up"`:

| | Landscape pair | Portrait pair |
|--|--|--|
| TouchPad | `left` / `right` | `up` / `down` |
| TouchPad Go | `up` / `down` | `left` / `right` |

The names can also shift with the LunaSysMgr build (a TouchPad build of LunaCE running on a Go, for example), so choose by model and then check the result:

```javascript
function isGo() {
    try {
        // deviceInfo is a JSON string, not an object
        return /\bgo\b/i.test(JSON.parse(PalmSystem.deviceInfo).modelName);
    } catch (e) {
        return false;
    }
}

function lockLandscape() {
    var first = isGo() ? "up" : "right";
    var other = isGo() ? "right" : "up";
    function portrait() { return window.innerHeight > window.innerWidth; }

    PalmSystem.setWindowOrientation(first);

    // Backstop: only act on a window that has settled in portrait.
    setTimeout(function() {
        if (!portrait()) { return; }
        setTimeout(function() {
            if (portrait()) { PalmSystem.setWindowOrientation(other); }
        }, 1200);
    }, 2000);
}
```

**Don't check early.** The window keeps the launcher's shape until the lock takes effect, about a second later. A TouchPad has reported 768×996 while already locked to landscape, so an eager check "corrects" a good window into portrait. No `resize` arrives if the window already had the right shape, so don't rely on that event alone.

### Following 180° flips while locked

`PalmSystem.screenOrientation` is less dependable than it looks:

- On the 9.7″ TouchPad it keeps following the tablet while the window is locked. On a Go running LunaCE it follows the lock instead.
- On TouchPad LunaCE and webOS CE its names are a quarter turn off those `setWindowOrientation` takes: held upside down it says `down`, which means `left`. So **don't pass `screenOrientation` back to `setWindowOrientation`** to freeze the current orientation; use `PalmSystem.windowOrientation`.
- Re-locking mid-turn makes Luna rotate three times. Wait for about 500 ms of stability.

The document's `orientationchange` event (`position`: 0/1 = face up/down, 2–5 = up/down/left/right) still fires while locked, but it is the raw sensor reading, before Luna's per-device remap.

A complete implementation, tested on both tablets, is `lib/Orientation.js` in [mlbatbat11](https://github.com/alan-morford/mlbatbat11). Known gap: launched in portrait on stock TouchPad Luna, its flips can be wrong for that session.

---

## Testing

- **Test on both tablets, in all four positions**, including the system keyboard in portrait. A result from one says nothing about the other.
- LunaSysMgr logs `ROTATION START m_currentUiOrientation = A, newOrientation = B` to `/var/log/messages` when a PDK app calls `PDL_SetOrientation` (3 = up, 4 = down, 5 = left, 6 = right).
- Log orientation only when it changes. `orientationchange` fires about 15 times a second and will push everything else out of `/var/log/messages`.

---

## See Also

- `webos://knowledge/pdk`: PDK setup, SDL and the display compositor
- `webos://knowledge/touch-and-gestures`: Enyo touch and gesture events
- `webos://knowledge/application-events`: `onWindowRotated`
- `webos://knowledge/preware-feeds`: board names and device gating for packages
