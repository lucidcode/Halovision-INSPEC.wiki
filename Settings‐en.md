## Audio

![INSPEC Audio Settings](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Audio Settings")

Controls the audio track played when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

### Media Volume

Controls the volume of the audio track. This is relative to the system's media volume which needs to be turned up.

### Audio Track

The audio track to play.

### Play White Noise

Plays audio tracks with silence to maintain connections to Bluetooth audio headphones and headbands.

### Reset Audio Track

Resets the audio track to the default.

## Vibration

![INSPEC Vibration Settings](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/vibration.png?raw=true "INSPEC Vibration Settings")

### Vibrate

Vibrates the phone when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

### Send Notifications

Sends notifications that can be configured to vibrate smartwatches when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers.

## LEDs

![INSPEC LED Settings](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/led.gif?raw=true "INSPEC LED Settings")

Controls how the LEDs flash when the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) triggers. The red, green, and blue LEDs can be combined to mix colors.

### Red

Toggles the red LED on and off.

### Green

Toggles the green LED on and off.

### Blue

Toggles the blue LED on and off.

### Interval

Configures the delay between turning the LEDs on and off.

Range: `1` - `1000` milliseconds.

### Flashes

Configures the amount of times to repeat flashing the LEDs.

Range: `1` - `32`.

## Algorithm

![INSPEC Algorithm Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Algorithm Settings")

### REM Detection

Monitors the video feed and triggers [Audio](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#audio) and [LEDs](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#leds) if 8 eye movements above the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold) are counted within a minute. Resets if any movement above the [Toss Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#toss-threshold) is detected.

### NREM1 Detection

Identifies sleep onset, the first stage of non-rapid eye movement (NREM) sleep, when no motion above the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold) is detected for the amount of time configured in the [NREM1 Delay](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#nrem1-delay). This can be used for Targeted Dream Incubation (TDI) and to assist with FILD after WBTB.

### Motion Detection

Monitors the video feed and triggers when any motion above the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold) is detected.

### Face Detection

Monitors the video feed and triggers when a face is detected.

### Trigger Threshold

The amount of pixels that must change between video frames for the [Algorithm](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#algorithm) to count it as a movement.

Range: `1` - `1000`.

### Toss Threshold

The amount of pixels that must change between video frames for the [REM Detection](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#rem-detection) algorithm to consider it a toss and turn movement and reset the eye movement count to 0.

### Toss Cooldown

The delay in seconds to wait before detecting eye movements again after a toss and turn movement was detected.

Range: `100` - `10000`.

### Pixel Threshold

The amount that a single pixel must changed between frames to be counted in the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold).

Range: `1` - `64`.

### Pixel Range

The amount of neighboring pixels in a row that must be above the [Pixel Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#pixel-threshold) for a pixel to be counted in the [Trigger Threshold](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#trigger-threshold). This filters out background noise from individual pixel fluctations.

Range: `1` - `64` pixels.

### Trigger Delay

The delay before triggering visual and audio alerts when REM is detected.

Range: `0` - `300` seconds.

### Trigger Interval

The amount of time to wait between triggers during extended REM periods.

Range: `1` - `30` minutes.

### NREM1 Delay

The amount of time to wait before triggering the [NREM1 Detection](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#nrem1-detection) algorithm.

Range: `1` - `10` minutes.

## Face Detection

![INSPEC Face Detection - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/face.png?raw=true "INSPEC Face Detection - Lucid Scribe Android")

### Track Face

Limits the variance detection to face regions detected with the Haar cascade classifier.

### TensorFlow

Limits the variance detection to face regions detected with TensorFlow.

### Track Eyes

Limits the algorithm to measure variances inside the region near the eyes. This filters breathing artifacts from mouth movements.

### Draw Face Region

Draws a rectangle around the face region.

### Artifact Filter

Filters artifacts, like body movements from breathing, by ignoring movements in the face region if there are movements outside the face region.

### Face Confidence

Lower confidence results in more detections, but less accurate.

### Face Stages

Lower stages results in a faster detection rate, but less accurate.

Range: `1` - `25`.

### Face Threshold

Higher threshold results in a higher detection rate, with more false positives.

Range: `0` - `1`.

### Face Scale Factor

Lower scale factor scales-down the image more and detects smaller objects.

Range: `1` - `2`.

## Network Settings

![INSPEC Network Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/network.png?raw=true "INSPEC Network Settings - Lucid Scribe Android")

### IP Address

The IP address of the INSPEC device.

### Image Quality

Controls the image compression quality. Better quality increases the image size and may cause lag on slow Wi-Fi networks and older phones.

Range: `20` - `100`.

### Wi-Fi

When enabled, the camera will connect to the configured Wi-Fi [Network Name](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#network-name) using the [Security Key](https://github.com/lucidcode/Halovision-INSPEC/wiki/Settings%E2%80%90en#security-key). Any device connected to the Wi-Fi network can then access the camera's video stream on port `8080`.

#### Network Name

The name of the Wi-Fi network to connect to.

#### Security Key

The password for the Wi-Fi network.

### Access Point

When enabled, the camera will broadcast a Wi-Fi access point that you can connect to from your pc or mobile device in order to stream the video feed on port `8080`.

#### Access Point Name

The name of the Wi-Fi access point that the device broadcasts.

#### Access Point Password

The password to connect to the Wi-Fi access point.

### Start Second Stream

Starts a second video stream on port `8082` in order to connect from Lucid Scribe Desktop in parallel.

## Camera Settings

![INSPEC Camera Settings - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Camera Settings")

### Pixel Format

Configures the pixel format for the camera.

- `Grayscale`: 8-bits per pixel (black-and-white).
- `RGB565`: 16-bits per pixel (color).

### Horizontal Mirror

Mirrors the camera image.

### Vertical Flip

Flips the camera image vertically.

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