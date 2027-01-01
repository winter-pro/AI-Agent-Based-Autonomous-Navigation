# AI Agent-Based Autonomous Navigation

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

An engineering research project at the University of Peradeniya investigating natural-language interaction and safe autonomous navigation on a Quanser QBot / Kobuki mobile robot.

## Objectives

- Restore robot communication using a Raspberry Pi 4 and ROS 2.
- Integrate Xbox 360 Kinect RGB-D perception, odometry, mapping and obstacle avoidance.
- Enable voice-driven navigation, contextual questions and safe return-to-home.
- Develop a modular AI semantic layer and mobile interface.

## Proposed architecture

```mermaid
flowchart TD
 A[Mobile app / Voice] --> B[AI semantic layer]
 B --> C[Deterministic goal validation]
 C --> D[ROS 2 / Nav2]
 E[Kinect RGB-D] --> D
 F[Wheel odometry and sensors] --> D
 D --> G[Local safety and motion control]
 G --> H[Kobuki mobile base]
 H --> F
```

AI processing and simulation may run on a laptop; local safety must remain independent of the language model.

## Hardware and software

| Component | Platform |
|---|---|
| Robot | Quanser QBot / Yujin Kobuki |
| Host | Raspberry Pi 4, 4 GB RAM |
| OS | Ubuntu Server 24.04 LTS, ARM64 |
| Middleware | ROS 2 Jazzy |
| Depth sensor | Xbox 360 Kinect V1 |
| Navigation | Nav2 (planned) |
| AI orchestration | LangGraph (planned) |

## Development status — 2026-12-31

| Milestone | Status | Evidence / remaining work |
|---|---|---|
| Raspberry Pi 4, Ubuntu and SSH | ✅ Operational | Remote terminal connection restored |
| ROS 2 Jazzy and upstream Kobuki workspace | ✅ Operational | Existing workspace sources and launches |
| Kobuki hardware driver | ✅ Verified at runtime | Non-simulation mode on `/dev/kobuki`; controller reports hardware 1.0.4 / firmware 1.1.4 |
| ROS 2 robot topics | ✅ Available | Velocity and odometry interfaces discovered |
| Safe motion and odometry validation | 🟡 In progress | User proceeded after manual-control test; no logged wheel/encoder/odometry measurements yet |
| Kinect V1 USB recognition | ✅ Verified | Microsoft Kinect motor, audio and camera enumerated |
| OpenNI2 compatibility | ✅ Verified | Built libfreenect 0.7.5 bridge; one Kinect device listed |
| ROS 2 RGB/depth topics | ✅ Available | Camera node exposes image and camera-info topics |
| Live RGB/depth frame rates and validity | 🟡 Pending | Topic availability is not proof of valid frames |
| Depth-to-LaserScan and SLAM | ⬜ Pending | Verify depth stream, scan geometry and TF before mapping |
| Localization and Nav2 | ⬜ Pending | Validate odometry, map and costmaps before autonomous motion |
| Conversational navigation / AI and mobile interface | ⬜ Planned | Keep safety and motion validation deterministic |

### Latest integration evidence

![Kinect detected by OpenNI2 after bridge installation](docs/images/kinect-device-detection.webp)

*OpenNI2 reports `freenect://0` from Microsoft. Device recognition is successful; LED/serial query warnings remain.*

![ROS 2 RGB and depth topics](docs/images/ros-camera-topics.webp)

*ROS 2 camera topics are available. Live frame rates and measurements still require verification.*

See the [31 December integration report](docs/integration-2026-12-31.md) for additional screenshots, commands, observed limitations and the next test checklist.

## Documentation

- [Installation and troubleshooting](docs/setup.md)
- [Hardware and safety](docs/hardware.md)
- [Development log](CHANGELOG.md)
- [31 December integration report and evidence](docs/integration-2026-12-31.md)
- [Team contribution and review workflow](CONTRIBUTING.md)

## Upstream references

- [IntelligentRoboticsLabs/kobuki](https://github.com/IntelligentRoboticsLabs/kobuki) — existing ROS 2 baseline; not original work of this project.
- [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/)
- [Nav2](https://docs.nav2.org/)
- [libfreenect](https://github.com/OpenKinect/libfreenect)

Third-party source code remains separate and subject to its respective licenses.

## Project history

This repository was originally named Voice-Command-Actuated-Tracking-System-for-a-Twin-Rotor. Its current focus is conversational mobile robot navigation.
