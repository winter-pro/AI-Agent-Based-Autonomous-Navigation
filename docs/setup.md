# Raspberry Pi and ROS 2 setup

Tested environment: Raspberry Pi 4, Ubuntu Server 24.04 LTS ARM64, ROS 2 Jazzy Desktop.

## Initial setup

Flash Ubuntu Server 24.04 64-bit, configure Wi-Fi, SSH and a local user. Use your own credentials.

```bash
ssh USER@HOST.local
lsb_release -a
uname -m
sudo apt update
sudo apt upgrade
```

Follow the [official ROS Jazzy installation guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) to configure the ROS apt source, then install:

```bash
sudo apt install ros-jazzy-desktop
source /opt/ros/jazzy/setup.bash
```

Add the source command to ~/.bashrc once if desired.

## Verified communication test

Run in separate SSH terminals, sourcing ROS in each:

```bash
ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_py listener
```

The listener received the published messages.

## Troubleshooting

The initial desktop installation encountered dependency conflicts. The Ubuntu apt source lacked noble-updates. Enabling noble-updates and noble-backports in the existing Ubuntu source stanza, retaining noble-security, then updating and upgrading resolved the observed installation issue. Back up apt configuration before editing. Do not replace unrelated source entries.

## Upstream workspace

```bash
sudo apt install git python3-colcon-common-extensions python3-rosdep python3-vcstool build-essential
mkdir -p ~/kobuki_ws/src
cd ~/kobuki_ws/src
git clone -b jazzy https://github.com/IntelligentRoboticsLabs/kobuki.git
vcs import < kobuki/thirdparty.repos
```

Clone, third-party import and the workspace build were completed (51 packages, 41 min 58 s; 37 packages emitted stderr; no failed packages reported). The following commands record the dependency/build workflow; do not rerun unnecessarily on the already-built robot:

```bash
sudo apt install libusb-1.0-0-dev libftdi1-dev libuvc-dev
cd ~/kobuki_ws
find src -name '*kobuki*.rules'
# Inspect and install the appropriate upstream udev rule before proceeding.
# Run sudo rosdep init only if not already initialized.
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro jazzy
colcon build --symlink-install --parallel-workers 1
```

Review dependency errors before building. The ARM64 workspace build has succeeded; camera compatibility required additional work (see below).

## Start the existing Kobuki workspace

Source ROS and its overlay in every new terminal. In one terminal:

```bash
cd ~/kobuki_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch kobuki kobuki.launch.py
```

The observed driver reported hardware 1.0.4, firmware 1.1.4, `/dev/kobuki`, non-simulation mode and a 0.6 s velocity-command timeout. Confirm robot telemetry, stop behavior and odometry before unsupervised motion. Keep wheels safely clear and an independent stop available during tests.

## Kinect V1 compatibility and camera startup

The stock OpenNI2 package initially returned zero devices although USB enumeration succeeded. The working bridge was built from upstream libfreenect; see the [integration report](integration-2026-12-31.md) for the installation sequence and verification commands. On the already-configured robot, start the camera in a separate terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/kobuki_ws/install/setup.bash
ros2 run openni2_camera list_devices
ros2 launch openni2_camera camera_only.launch.py
```

Expected device recognition: one Microsoft Kinect at `freenect://0`. Check topic names and live sample rates from another sourced terminal. The observed depth topic is `/camera/depth/image`, not `/camera/depth/image_raw`. Live streams have not yet been validated.
