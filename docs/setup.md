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

Clone and third-party import were completed. The following are proposed next steps, not verified as successful:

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

Review dependency errors before building. ARM64 build success is not yet established. Simulation and camera packages may require additional compatibility work.
