# Development log

## 2026-12-31 — Kobuki runtime and Kinect V1 bridge

- Restored SSH access and launched the existing ROS 2 Jazzy Kobuki workspace on Raspberry Pi 4.
- Confirmed driver communication in non-simulation mode on `/dev/kobuki`, including hardware and firmware version response; robot state publisher initialized.
- Confirmed robot topics and proceeded through a manual motion test; quantitative motor and odometry evidence remains pending.
- Confirmed Kinect USB enumeration. OpenNI2 initially listed zero devices; libfreenect recognized the sensor independently.
- Installed libfreenect libraries and compiled the OpenNI2-FreenectDriver (libfreenect v0.7.5) on ARM64, then integrated it into OpenNI2's driver directory.
- Confirmed one Kinect device (`freenect://0`) via OpenNI2, with LED-control and serial-number query warnings.
- Launched the ROS 2 OpenNI2 camera node and confirmed RGB/depth image and calibration topics.
- Added evidence screenshots, runtime instructions and next-stage test checklist.
- Pending: sustain valid RGB/depth streaming, measure odometry and verify safety stop, depth-to-scan conversion, mapping, localization, Nav2 and AI semantic integration.

## 2026-12-15 — Initial QBot documentation

- Renamed repository to AI-Agent-Based-Autonomous-Navigation.
- Recorded successful Ubuntu Server 24.04 ARM64 and ROS 2 Jazzy setup.
- Recorded resolution of Ubuntu apt dependency conflict and successful ROS talker/listener test.
- Recorded Kobuki FTDI serial and Kinect USB enumeration.
- Recorded upstream Jazzy branch clone and third-party repository import.
- Added setup, hardware safety and project architecture documentation.
- Pending: dependency installation, build, controller telemetry, motor tests, RGB-D streaming, navigation and AI integration.
