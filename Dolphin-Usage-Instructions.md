## Connecting to DorsalVR Devices

First run DorsalVR, [as explained in the Readme](https://github.com/MichaelJW/DorsalVR/), and then run Dolphin. (I recommend using [the latest beta version](https://dolphin-emu.org/download/).)

Click **Options > Controller Settings**, and click **Alternate Input Sources**. Tick **Enable** in the **DSU Client** tab, click **Add...**, and enter:

- **Description**: `DorsalVR`
- **Server IP Address**: `127.0.0.1`
- **Server Port**: `26659` (Change this if you used the `-port=NNNNN` command line option.)

Click **Add** and then **Close** the **Alternate Input Sources** window.

Tick **Background Input** and **Continuous Scanning**. 

Now Dolphin should be able to receive the controller data coming from DorsalVR. But you still need to set up controller configurations.

## Setup (Pre-Made Configs)

First, find your Dolphin config files folder (usually `\Documents\Dolphin Emulator\Config\`). These configs were all made and tested using Oculus Touch second generation controllers, so may not be suitable for all types of VR controller.

### Wii Remote Configs

In your `\Profiles\Wiimote\` folder, create a new file called `DorsalVR - Wiimote (Gyro Pointer).ini`, paste the following into it, and save it:

```text
[Profile]
Device = DSUClient/1/DorsalVR
Buttons/A = `DSUClient/2/DorsalVR:Circle`
Buttons/B = `DSUClient/2/DorsalVR:L2`
Buttons/1 = Cross
Buttons/2 = Circle
Buttons/- = `L3`
Buttons/+ = `DSUClient/2/DorsalVR:L3`
Buttons/Home = RETURN
IMUAccelerometer/Up = `DSUClient/2/DorsalVR:Accel Up`
IMUAccelerometer/Down = `DSUClient/2/DorsalVR:Accel Down`
IMUAccelerometer/Left = `DSUClient/2/DorsalVR:Accel Left`
IMUAccelerometer/Right = `DSUClient/2/DorsalVR:Accel Right`
IMUAccelerometer/Forward = `DSUClient/2/DorsalVR:Accel Forward`
IMUAccelerometer/Backward = `DSUClient/2/DorsalVR:Accel Backward`
IMUGyroscope/Pitch Up = `DSUClient/2/DorsalVR:Gyro Pitch Up`
IMUGyroscope/Pitch Down = `DSUClient/2/DorsalVR:Gyro Pitch Down`
IMUGyroscope/Roll Left = `DSUClient/2/DorsalVR:Gyro Roll Left`
IMUGyroscope/Roll Right = `DSUClient/2/DorsalVR:Gyro Roll Right`
IMUGyroscope/Yaw Left = `DSUClient/2/DorsalVR:Gyro Yaw Left`
IMUGyroscope/Yaw Right = `DSUClient/2/DorsalVR:Gyro Yaw Right`
IMUIR/Recenter = `DInput/0/Keyboard Mouse:SPACE`
Extension = Nunchuk
Nunchuk/Buttons/C = L2
Nunchuk/Buttons/Z = L1
Nunchuk/Stick/Up = `Left Y+`
Nunchuk/Stick/Down = `Left Y-`
Nunchuk/Stick/Left = `Left X-`
Nunchuk/Stick/Right = `Left X+`
Nunchuk/IMUAccelerometer/Up = `DSUClient/1/DorsalVR:Accel Up`
Nunchuk/IMUAccelerometer/Down = `DSUClient/1/DorsalVR:Accel Down`
Nunchuk/IMUAccelerometer/Left = `DSUClient/1/DorsalVR:Accel Left`
Nunchuk/IMUAccelerometer/Right = `DSUClient/1/DorsalVR:Accel Right`
Nunchuk/IMUAccelerometer/Forward = `DSUClient/1/DorsalVR:Accel Forward`
Nunchuk/IMUAccelerometer/Backward = `DSUClient/1/DorsalVR:Accel Backward`
D-Pad/Up = `DSUClient/2/DorsalVR:Left Y+`
D-Pad/Down = `DSUClient/2/DorsalVR:Left Y-`
D-Pad/Left = `DSUClient/2/DorsalVR:Left X-`
D-Pad/Right = `DSUClient/2/DorsalVR:Left X+`
```

In the same folder, create another new file called `DorsalVR - Wiimote (Screen Pointer).ini`, paste the following into it, and save:

```text
[Profile]
Device = DSUClient/1/DorsalVR
Buttons/A = `DSUClient/2/DorsalVR:Circle`
Buttons/B = `DSUClient/2/DorsalVR:L2`
Buttons/1 = Cross
Buttons/2 = Circle
Buttons/- = `L3`
Buttons/+ = `DSUClient/2/DorsalVR:L3`
Buttons/Home = RETURN
IR/Down = (`DSUClient/0/DorsalVR:Pad N`+`DSUClient/0/DorsalVR:Pad S`+`DSUClient/0/DorsalVR:R1`+`DSUClient/0/DorsalVR:R2`)/2-1
IR/Right = (`DSUClient/0/DorsalVR:Pad W`+`DSUClient/0/DorsalVR:Pad E`+`DSUClient/0/DorsalVR:L1`+`DSUClient/0/DorsalVR:L2`)/2-1
IMUAccelerometer/Up = `DSUClient/2/DorsalVR:Accel Up`
IMUAccelerometer/Down = `DSUClient/2/DorsalVR:Accel Down`
IMUAccelerometer/Left = `DSUClient/2/DorsalVR:Accel Left`
IMUAccelerometer/Right = `DSUClient/2/DorsalVR:Accel Right`
IMUAccelerometer/Forward = `DSUClient/2/DorsalVR:Accel Forward`
IMUAccelerometer/Backward = `DSUClient/2/DorsalVR:Accel Backward`
IMUGyroscope/Pitch Up = `DSUClient/2/DorsalVR:Gyro Pitch Up`
IMUGyroscope/Pitch Down = `DSUClient/2/DorsalVR:Gyro Pitch Down`
IMUGyroscope/Roll Left = `DSUClient/2/DorsalVR:Gyro Roll Left`
IMUGyroscope/Roll Right = `DSUClient/2/DorsalVR:Gyro Roll Right`
IMUGyroscope/Yaw Left = `DSUClient/2/DorsalVR:Gyro Yaw Left`
IMUGyroscope/Yaw Right = `DSUClient/2/DorsalVR:Gyro Yaw Right`
IMUIR/Enabled = False
IMUIR/Recenter = `DInput/0/Keyboard Mouse:SPACE`
Extension = Nunchuk
Nunchuk/Buttons/C = L2
Nunchuk/Buttons/Z = L1
Nunchuk/Stick/Up = `Left Y+`
Nunchuk/Stick/Down = `Left Y-`
Nunchuk/Stick/Left = `Left X-`
Nunchuk/Stick/Right = `Left X+`
Nunchuk/IMUAccelerometer/Up = `DSUClient/1/DorsalVR:Accel Up`
Nunchuk/IMUAccelerometer/Down = `DSUClient/1/DorsalVR:Accel Down`
Nunchuk/IMUAccelerometer/Left = `DSUClient/1/DorsalVR:Accel Left`
Nunchuk/IMUAccelerometer/Right = `DSUClient/1/DorsalVR:Accel Right`
Nunchuk/IMUAccelerometer/Forward = `DSUClient/1/DorsalVR:Accel Forward`
Nunchuk/IMUAccelerometer/Backward = `DSUClient/1/DorsalVR:Accel Backward`
D-Pad/Up = `DSUClient/2/DorsalVR:Left Y+`
D-Pad/Down = `DSUClient/2/DorsalVR:Left Y-`
D-Pad/Left = `DSUClient/2/DorsalVR:Left X-`
D-Pad/Right = `DSUClient/2/DorsalVR:Left X+`
```

The two profiles are almost identical; both use the right hand controller as the Wii remote and the left hand controller as the Nunchuk. They differ only in how the virtual screen pointer is set:

- The first calculates the position on the virtual screen that the virtual pointer is aimed at and uses that. This is more accurate and not prone to drift, but doesn't take tilting into account, making it impossibe to rotate the pointer.
- The second uses accelerometer and gyroscope data to calculate where the pointer is. This is prone to drift (and so will need to be recalibrated frequently by using the `Recenter` button, set to **Space** by default) but takes tilting into account.

Both profiles attach a Nunchuk by default. You can detach the virtual Nunchuk in Dolphin's **Controller** settings, under **General and Options > Extension**. (If the Nunchuk analog stick appears to get stuck in one direction, detach it and then reattach it using this method.)

| Wii Controller | VR Controller |
|----------------|---------------|
| Remote A | RH: Primary face button |
| Remote B | RH: Trigger |
| Remote 1 | LH: Secondary face button |
| Remote 2 | LH: Primary face button |
| Remote - | LH: Thumbstick click |
| Remote + | RH: Thumbstick click |
| Remote D-Pad | RH: Thumbstick |
| Nunchuk analog stick | LH: Thumbstick |
| Nunchuk C | LH: Trigger |
| Nunchuk Z | LH: Grip |

("LH" and "RH": "Left Hand" and "Right Hand".)

### Gamecube Controller Configs

In your `\Profiles\GCPad\` folder, create a new file called `DorsalVR - Gamecube (Stick-Stick).ini`, paste the following into it, and save it:

```text
[Profile]
Device = DSUClient/1/DorsalVR
Buttons/A = `DSUClient/2/DorsalVR:Circle`
Buttons/B = `DSUClient/2/DorsalVR:Cross`
Buttons/X = Circle
Buttons/Y = Cross
Buttons/Z = `DSUClient/2/DorsalVR:L1`
Buttons/Start = `DSUClient/2/DorsalVR:L3`
Main Stick/Up = `Left Y+`
Main Stick/Down = `Left Y-`
Main Stick/Left = `Left X-`
Main Stick/Right = `Left X+`
Main Stick/Modifier = `Shoulder L`
Main Stick/Modifier/Range = 50.000000000000000
C-Stick/Up = `DSUClient/2/DorsalVR:Left Y+`
C-Stick/Down = `DSUClient/2/DorsalVR:Left Y-`
C-Stick/Left = `DSUClient/2/DorsalVR:Left X-`
C-Stick/Right = `DSUClient/2/DorsalVR:Left X+`
C-Stick/Modifier = `Shoulder R`
C-Stick/Modifier/Range = 50.000000000000000
Triggers/L = `L2`
Triggers/R = `DSUClient/2/DorsalVR:L2`
Triggers/L-Analog = `L2`
Triggers/R-Analog = `DSUClient/2/DorsalVR:L2`
Rumble/Motor = `Motor L`&`Motor R`
D-Pad/Up = `L3`&`Left Y+`
D-Pad/Down = `L3`&`Left Y-`
D-Pad/Left = `L3`&`Left X-`
D-Pad/Right = `L3`&`Left X+`
```

Create another file in the same folder called `DorsalVR - Gamecube (Tilt-Stick).ini`, paste the following into it, and save it:

```text
[Profile]
Device = DSUClient/1/DorsalVR
Buttons/A = `DSUClient/2/DorsalVR:Circle`
Buttons/B = `DSUClient/2/DorsalVR:Cross`
Buttons/X = Circle
Buttons/Y = Cross
Buttons/Z = `DSUClient/2/DorsalVR:L1`
Buttons/Start = `DSUClient/2/DorsalVR:L3`
Main Stick/Up = `Accel Up`
Main Stick/Down = `Accel Down`
Main Stick/Left = `Accel Right`
Main Stick/Right = `Accel Left`
Main Stick/Modifier = `Shoulder L`
Main Stick/Modifier/Range = 50.000000000000000
Main Stick/Calibration = 599.77 679.06 707.01 735.40 775.14 808.47 772.86 739.80 764.16 775.25 768.29 798.71 900.14 951.77 863.39 901.89 791.28 628.13 590.08 570.47 493.73 455.80 468.47 463.57 476.91 470.43 483.75 534.14 584.52 598.86 632.24 613.49
C-Stick/Up = `DSUClient/2/DorsalVR:Left Y+`
C-Stick/Down = `DSUClient/2/DorsalVR:Left Y-`
C-Stick/Left = `DSUClient/2/DorsalVR:Left X-`
C-Stick/Right = `DSUClient/2/DorsalVR:Left X+`
C-Stick/Modifier = `Shoulder R`
C-Stick/Modifier/Range = 50.000000000000000
C-Stick/Calibration = 100.00 101.96 108.24 111.04 117.08 115.69 107.48 101.96 100.00 101.96 107.09 114.59 107.10 111.36 105.33 101.96 100.00 101.96 108.24 109.99 111.82 112.88 108.24 101.96 100.00 101.96 108.24 117.50 118.91 115.08 108.24 101.96
Triggers/L = `L2`
Triggers/R = `DSUClient/2/DorsalVR:L2`
Triggers/L-Analog = `L2`
Triggers/R-Analog = `DSUClient/2/DorsalVR:L2`
Rumble/Motor = `Motor L`&`Motor R`
D-Pad/Up = `Left Y+`
D-Pad/Down = `Left Y-`
D-Pad/Left = `Left X-`
D-Pad/Right = `Left X+`
```

The two profiles only differ in how they treat the control stick and D-Pad:

- The first uses the left hand controller's thumbstick (or equivalent) as the control stick; clicking the thumbstick while moving it acts as the D-Pad.
- The second uses the left hand controller's thumbstick as the D-Pad and the left hand controller's _tilt_ as the control stick; tilt the controller forwards to simulate pushing the control stick forwards, and so on. (You may want to recalibrate this for your own comfort.)

| GameCube Controller | VR Controllers |
|--|--|
| A button | RH: Primary face button |
| B button | RH: Secondary face button |
| Y button | LH: Primary face button |
| Z button | LH: Secondary face button |
| L trigger | LH: Trigger |
| R trigger | RH: Trigger |
| Z button | RH: Grip |
| Start button | RH: Thumbstick click |
| C-Stick | RH: Thumbstick |

("LH" and "RH": "Left Hand" and "Right Hand".)
