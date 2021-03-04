## Connecting to DorsalVR Devices

First run DorsalVR, [as explained in the Readme](https://github.com/MichaelJW/DorsalVR/), and then run Dolphin. (I recommend using [the latest beta version](https://dolphin-emu.org/download/).)

Click **Options > Controller Settings**, and click **Alternate Input Sources**. Tick **Enable** in the **DSU Client** tab, click **Add...**, and enter:

- **Description**: `DorsalVR`
- **Server IP Address**: `127.0.0.1`
- **Server Port**: `26659` (Change this if you used the `-port=NNNNN` command line option.)

Click **Add** and then **Close** the **Alternate Input Sources** window.

Tick **Background Input** and **Continuous Scanning**. 

Now Dolphin should be able to receive the controller data coming from DorsalVR. But you still need to set up controller configurations.

## Easy Setup

Find your Dolphin config files folder (usually `\Documents\Dolphin Emulator\Config\`). 

### Gamecube Controller Config

In your `\Profiles\GCPad\` folder, create a new file called `DorsalVR - Gamecube.ini`, paste the following into it, and save it:

```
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

### Wii Remote Config

In your `\Profiles\GCPad\` folder, create a new file called `DorsalVR - Wiimote (Gyro Pointer).ini`, paste the following into it, and save it:

```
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

```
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

