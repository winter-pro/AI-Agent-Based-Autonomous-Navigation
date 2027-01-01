# Hardware integration and safety

## Observed hardware

- Quanser QBot using a Yujin Kobuki mobile base.
- Raspberry Pi 4 (4 GB).
- Xbox 360 Kinect V1.

## Verified detection

Linux enumerated the Kobuki FTDI USB serial interface (0403:6001), with /dev/ttyUSB0, and Kinect USB devices. USB enumeration alone does not verify the motor controller or depth streaming. On 31 December, the ROS 2 Kobuki driver subsequently received a hardware/firmware version response in real-hardware mode and OpenNI2 recognized one Kinect after installing the compatibility bridge. These are separate from measured motor/odometry and valid-frame tests.

```bash
lsusb
ls -l /dev/ttyUSB*
ls -l /dev/serial/by-id/
groups
```

If serial access is required, add the user to dialout and log out and back in.

## Safety gates

The legacy control interface was reported damaged. Inspect and isolate damaged electronics and verify supply voltage, polarity, grounding and USB backfeeding before applying power. Use appropriate original or verified power supplies. Kinect V1 requires external power and USB data; do not feed its supply voltage into Raspberry Pi USB.

Do not command motors until the internal controller and wiring are verified, telemetry is available, the robot is safely supported with wheels clear, and an independent stop mechanism is available.

## Next tests

1. Read battery and sensor telemetry without motion; verify the independent stop and supply under load.
2. Verify encoder and odometry data.
3. Perform bounded low-speed motor tests under supervision.
4. Validate Kinect RGB and depth streams using the now-installed OpenNI2/libfreenect compatibility driver, including frame rate, calibration and usable depth values.
5. Integrate mapping, localization and collision avoidance.
