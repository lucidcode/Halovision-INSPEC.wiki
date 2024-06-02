## Audio

![INSPEC Audio Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Audio Settings")

### Media Volume

Controls the volume of the audio track played when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers. This is relative to the system's media volume which needs to be turned up.

### Audio Track

The audio track to play when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

### Reset Audio Track

Resets the audio track to the default.

## LEDs

![INSPEC LED Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/led.gif?raw=true "INSPEC LED Settings")

Controls how the LEDs flash when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers. The red, green, and blue LEDs can be combined to mix colors.

### Red

Toggles the red LED on and off.

### Green

Toggles the red LED on and off.

### Blue

Toggles the red LED on and off.

### Interval

Configures the delay between turning the LEDs on and off when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

Range: `1` - `1000`.

### Flashes

Configures the amount of times to repeat flashing the LEDs when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

Range: `1` - `32`.

## Algorithm

![INSPEC Algorithm Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Algorithm Settings")

### REM Detection

Monitors the video feed and triggers [Audio](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#audio) and [LEDs](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#leds) if 8 eye movements above the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold) are counted within a minute. Resets if any movement above the [Toss Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#toss-threshold) is detected.

### Motion Detection

Monitors the video feed for any motion above the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold).

### Trigger Threshold

The amount of pixels that must change between video frames for the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) to count it as a movement.

Range: `1` - `1000`.

### Toss Threshold

The amount of pixels that must change between video frames for the [REM Detection](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#rem-detection) algorithm to consider it a toss and turn movement and reset the eye movement count to 0.

Range: `100` - `100000`.

### Pixel Threshold

The amount that a single pixel must changed between frames to be counted in the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold).

Range: `1` - `64`.

### Pixel Range

The amount of neighboring pixels in a row that must be above the [Pixel Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#pixel-threshold) for a pixel to be counted in the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold). This filters out background noise from individual pixels changing.

Range: `1` - `64`.

## Network Settings

![INSPEC Network Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/network.png?raw=true "INSPEC Network Settings - Lucid Scribe Android")

### Access Point

When enabled, the camera will broadcast a Wi-Fi access point that you can connect to from your pc or mobile device in order to stream the video feed on port 8080.

#### Access Point Name

The name of the Wi-Fi access point that the device broadcasts.

#### Access Point Password

The password to connect to the Wi-Fi access point.

### Wi-Fi

When enabled, the camera will connect to the configured Wi-Fi [Network Name](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#network-name) using the [Security Key](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#security-key). Any device connected to the Wi-Fi network can then access the camera's video stream on port 8080.

#### Network Name

The name of the Wi-Fi network to connect to.

#### Security Key

The password for the Wi-Fi network.

## Camera Settings

![INSPEC Camera Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Camera Settings")

### Pixel Format

Configures the pixel format for the camera.

- `Grayscale`: 8-bits per pixel (black-and-white).
- `RGB565`: 16-bits per pixel (color).

### Brightness

Configures the camera image brightness.

Range: `-3` to `+3`.

### Contrast

Configures the camera image contrast.

Range: `-3` to `+3`.

### Saturation

Configures the camera image saturation.

Range: `-3` to `+3`.

## Reset to Defaults

Resets to the default settings.