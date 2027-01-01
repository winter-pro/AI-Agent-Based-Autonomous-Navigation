# Robot integration report — 31 December 2026

## Platform

Quanser QBot / Yujin Kobuki, Raspberry Pi 4 (Ubuntu Server 24.04 ARM64, ROS 2 Jazzy), Xbox 360 Kinect V1. The existing `~/kobuki_ws` workspace is retained; do not reinstall ROS or replace the project workspace.

## 1. Kobuki runtime

The Raspberry Pi was reachable over the network and the existing ROS launch succeeded:

```bash
cd ~/kobuki_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch kobuki kobuki.launch.py
```

Observed driver results: `/dev/kobuki`, real-hardware mode, hardware 1.0.4, firmware 1.1.4, IMU heading enabled, robot-state publisher initialized and a 0.6 s velocity timeout. A warning for missing velocity commands appeared while idle. The robot command and odometry topics were available; the user proceeded after being given manual-motion test instructions, but logged wheel motion, battery/sensor telemetry and measured odometry were not supplied. Continue controlled validation before enabling autonomous motion.

## 2. USB detection

```bash
lsusb
```

| Device | USB ID |
|---|---|
| Kinect motor | 045e:02c2 |
| Kinect audio | 045e:02ad |
| Kinect camera | 045e:02ae |
| Kobuki FT232 serial | 0403:6001 |

![Terminal showing Kinect and Kobuki USB devices](images/usb-enumeration.webp)

*USB device enumeration, not a depth streaming test.*

## 3. Kinect V1 OpenNI2 compatibility

The existing ROS 2 environment includes `openni2_camera`, `depth_image_proc` and `depthimage_to_laserscan`. Initially `ros2 run openni2_camera list_devices` found zero devices. Installing libfreenect allowed direct device recognition, but OpenNI2 still needed its Freenect bridge.

The following records the successful build and integration workflow. Rebuild only if required; avoid creating a nested build directory. Upstream sources are separate from this repository.

```bash
sudo apt install libfreenect-dev libfreenect-bin
sudo apt install git cmake build-essential libusb-1.0-0-dev libopenni2-dev
# Clone only if ~/libfreenect is not already present.
cd ~
git clone https://github.com/OpenKinect/libfreenect.git
cd ~/libfreenect
mkdir -p build
cd build
cmake .. -DBUILD_OPENNI2_DRIVER=ON -DBUILD_EXAMPLES=OFF
make -j2
find ~/libfreenect/build -iname '*FreenectDriver*'
```

![Successful compilation and generated shared libraries](images/freenect-driver-build.webp)

*Compiler warnings were emitted, but the build reached 100% and generated libFreenectDriver.so with version 0.7.5.*

On the tested ARM64 system, the driver was installed into the OpenNI2 plugin directory:

```bash
# Verify the paths exist before copying; back up any existing driver.
sudo cp -a ~/libfreenect/build/lib/OpenNI2-FreenectDriver/libFreenectDriver.so* /usr/lib/aarch64-linux-gnu/OpenNI2/Drivers/
ldd /usr/lib/aarch64-linux-gnu/OpenNI2/Drivers/libFreenectDriver.so
sudo ldconfig
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Check for missing dependencies in the `ldd` output. Reconnect the Kinect USB connection only after stopping active camera processes. Use the Kinect's appropriate external power supply.

```bash
source /opt/ros/jazzy/setup.bash
source ~/kobuki_ws/install/setup.bash
ros2 run openni2_camera list_devices
```

![One Microsoft Kinect device discovered](images/kinect-device-detection.webp)

*OpenNI2 reported one Kinect device, URI freenect://0, using libfreenect v0.7.5. A LIBUSB_ERROR_IO LED-control warning and serial-number query failure were also observed. These do not prove depth streaming or camera health.*

## 4. Camera ROS 2 interfaces

```bash
ros2 launch openni2_camera camera_only.launch.py
```

In a separate sourced terminal, `ros2 topic list` exposed:

| Topic | Purpose |
|---|---|
| `/camera/depth/image` | Depth image |
| `/camera/depth/camera_info` | Depth intrinsics |
| `/camera/depth_raw/image` | Raw depth image |
| `/camera/depth_raw/camera_info` | Raw depth intrinsics |
| `/camera/rgb/image_raw` | RGB image |
| `/camera/rgb/camera_info` | RGB intrinsics |
| `/camera/projector/camera_info` | Projector calibration interface |
| `/tf_static` | Static transforms |

![ROS 2 camera topic list](images/ros-camera-topics.webp)

*The camera node exposes depth and RGB channels. No frame-rate or image-content evidence has yet been recorded.*

## 5. Next test checklist

- [ ] Check depth publication: `ros2 topic hz /camera/depth/image`.
- [ ] Check RGB publication: `ros2 topic hz /camera/rgb/image_raw`.
- [ ] Inspect one depth frame's encoding: `ros2 topic echo /camera/depth/image --once --field encoding`.
- [ ] Verify calibration, plausible depth distances, stable frame timing and image quality.
- [ ] Confirm Kobuki sensor/odometry data, measured motion and safe stopping before autonomous tests.
- [ ] Convert depth image and camera intrinsics into a virtual LaserScan, verify TF and range geometry.
- [ ] Validate the scan and build a map using SLAM Toolbox.
- [ ] Configure localization, Nav2 costmaps and motion limits.
- [ ] Integrate the AI semantic layer and mobile interface only after deterministic navigation and safety validation.

No new robot source code or ROS configuration files were generated during this documentation update; commands describe the observed installed system. The repository does not yet contain fully implemented mapping, autonomous control or AI integration.

## References

- [OpenKinect/libfreenect](https://github.com/OpenKinect/libfreenect)
- [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/)
- [Nav2](https://docs.nav2.org/)
