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

## Development status — 2026-12-15

- [x] Ubuntu Server and SSH setup
- [x] ROS 2 Jazzy Desktop installation
- [x] ROS publisher/subscriber demo
- [x] Kobuki FTDI USB interface and serial device detection
- [x] Kinect USB enumeration
- [x] Clone Jazzy branch of upstream Kobuki project and import third-party repositories
- [x] Workspace build completed on Raspberry Pi 4: 51 packages in 41 min 58 s; 37 packages emitted stderr output, no failed packages reported. Runtime validation pending.
- [x] Verify ROS 2 package discovery and `kobuki_node/kobuki_ros_node` executable availability
- [ ] Verify internal controller, battery and sensor telemetry
- [ ] Safe motor and odometry testing
- [ ] Kinect RGB/depth streaming
- [ ] SLAM, localization and Nav2
- [ ] AI semantic layer and mobile application
- [ ] Integrated performance and safety evaluation

USB enumeration does not establish that motors, camera streaming or internal electronics are operational.

## Documentation

- [Installation and troubleshooting](docs/setup.md)
- [Hardware and safety](docs/hardware.md)
- [Development log](CHANGELOG.md)

## Upstream references

- [IntelligentRoboticsLabs/kobuki](https://github.com/IntelligentRoboticsLabs/kobuki) — existing ROS 2 baseline; not original work of this project.
- [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/)
- [Nav2](https://docs.nav2.org/)
- [libfreenect](https://github.com/OpenKinect/libfreenect)

Third-party source code remains separate and subject to its respective licenses.

## Project history

This repository was originally named Voice-Command-Actuated-Tracking-System-for-a-Twin-Rotor. Its current focus is conversational mobile robot navigation.
