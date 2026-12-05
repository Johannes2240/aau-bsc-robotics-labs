# AAU BSc Robotics Labs

[Lab 1](lab_01/README.md) starts with the Python ROS 2 tutorials in `turtlesim`, then applies the same ideas to a two-wheeled robot with lidar and a camera in Gazebo.

## What the reference robot does

The [diffdrive_bot walkthrough](lab_01/diffdrive_bot/README.md) shows how to view the robot in RViz, drive it by hand, and run the included Python nodes:

| Part | How it works |
| --- | --- |
| [Obstacle detector](lab_01/diffdrive_bot/scripts/obstacle_detector.py) | Reads `/scan` and publishes the nearest obstacle ahead on `/obstacle`. |
| [Drive controller](lab_01/diffdrive_bot/scripts/drive_controller.py) | Drives forward when enabled through `/drive_enable` and stops when an obstacle is too close. Use `/set_speed` to change its speed. |
| [Distance action](lab_01/diffdrive_bot/scripts/drive_distance_server.py) | Uses `/odom` to measure travel and hold the starting heading. The `/drive_distance` action reports progress and aborts if an obstacle blocks the way. |

The [lab_interfaces package](lab_01/lab_interfaces/) defines the `ObstacleInfo` message, `SetSpeed` service, and `DriveDistance` action used by the example.

## Requirements

- Ubuntu 22.04 with [ROS 2 Humble Desktop](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html).
- [Gazebo Harmonic with the matching `ros_gz` packages for Humble](https://gazebosim.org/docs/harmonic/ros_installation/#gazebo-harmonic-with-ros-2-humble). The simulator is started with `gz sim`.

Install the build tools and the extra ROS packages used in the walkthrough:

```bash
sudo apt install git ros-dev-tools ros-humble-xacro \
  ros-humble-joint-state-publisher-gui ros-humble-teleop-twist-keyboard
```

## Installation

Clone the repository into a ROS 2 workspace and build both lab packages:

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/ros2_ws/src
git clone https://github.com/Johannes2240/aau-bsc-robotics-labs.git ~/ros2_ws/src/aau-bsc-robotics-labs
cd ~/ros2_ws
colcon build --packages-up-to diffdrive_bot
source install/setup.bash
```

## Try the reference robot

Start Gazebo, RViz, and the example nodes:

```bash
ros2 launch diffdrive_bot control.launch.py
```

Once the robot is running, open a second terminal to inspect the obstacle topic and send a one-metre goal:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 topic echo /obstacle --once
ros2 run diffdrive_bot drive_distance_client.py 1.0
```

## Lab exercise

The [exercise](lab_01/EXERCISE.md) uses the reference robot as a starting point for your own submission:

1. Add a rear-facing depth camera and an IMU to the robot model, then bridge their Gazebo topics to ROS 2.
2. Write `turn_away` to drive forward when `/obstacle` reports a clear path. When an obstacle is too close, turn right if its angle is positive (to the left) and left otherwise. Add speed parameters, a status message, and services to enable the node and set its turn speed.
3. Implement `/rotate` by adding up successive yaw changes from `/odom`, wrapping each change to handle crossings at ±π. To drive a square, send a `/drive_distance` goal followed by a 90° `/rotate` goal for each side, waiting for each action to succeed before sending the next goal.
