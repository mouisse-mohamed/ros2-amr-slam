# ROS2 AMR — SLAM & Autonomous Navigation

An autonomous mobile robot (AMR) project built on **ROS2**, covering SLAM mapping, localisation and goal-based navigation with **Nav2**. The project is structured the way a deployable robot stack should be: clear frames, modular nodes, reproducible simulation first, then hardware integration.

> **Status:** portfolio project — simulation and architecture documented here; hardware bring-up notes to be added as the platform evolves.

## Highlights

- **SLAM mapping** with 2D LiDAR (slam_toolbox workflow): build, save and reload occupancy-grid maps
- **Localisation** on a known map (AMCL-style particle filter) with odometry + LiDAR fusion
- **Navigation** with Nav2: global planning, local control, costmaps and obstacle avoidance
- **Visualisation & debugging** in RViz2 — TF tree, scan, costmaps, planned path and robot footprint
- **Simulation-first development** in Gazebo before deployment on a differential-drive base

## System architecture

```text
LiDAR ──► /scan ─────────────► SLAM / AMCL ──► map → odom TF
Wheel encoders ──► /odom ────► odometry ─────► odom → base_link TF
IMU (optional) ──► fusion ───► state estimate
Nav2 planner + controller ──► /cmd_vel ──► motor driver / base controller
```

Key frames: `map → odom → base_link → laser`. Keeping this TF chain correct is the foundation of reliable mapping and navigation.

## Tech stack

| Layer | Technology |
| --- | --- |
| Middleware | ROS2 (Humble / Jazzy), DDS, `ros2` CLI |
| Mapping | slam_toolbox, occupancy grids |
| Localisation | AMCL, odometry, sensor fusion concepts |
| Navigation | Nav2, costmaps, behaviour trees |
| Simulation | Gazebo, RViz2 |
| Languages | Python, C++ |
| Platform | Differential-drive AMR, 2D LiDAR, embedded motor control |

## Getting started (simulation)

```bash
# Clone into a ROS2 workspace
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/mouisse-mohamed/ros2-amr-slam.git
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Typical workflow:

1. Launch the simulated robot and sensors in Gazebo.
2. Start SLAM and drive the robot to build a map.
3. Save the map, restart in localisation mode.
4. Send navigation goals in RViz2 and observe planning, control and recovery behaviours.

Exact launch files and parameters will be added with the source code; the workflow above describes the intended bring-up sequence.

## Engineering notes

- Tune costmap inflation and footprint to the real robot geometry — most navigation failures are geometry/configuration failures.
- Validate odometry before blaming SLAM: drive a known square and check closure error.
- Record rosbags during tests so mapping and navigation issues can be replayed offline.
- Treat safety as a feature: velocity limits, obstacle stop zones and a reliable e-stop path.

## Roadmap

- [ ] Publish robot description (URDF) and Gazebo world
- [ ] Add slam_toolbox and Nav2 parameter files with tuned values
- [ ] Hardware bring-up: LiDAR driver, motor controller, encoder calibration
- [ ] Waypoint patrol demo and rosbag-based regression tests

## Author

**Mouisse Mohamed** — Robotics & Embedded Systems Engineer, Fez, Morocco.
[LinkedIn](https://www.linkedin.com/in/mohamed-mouisse/) · [GitHub profile](https://github.com/mouisse-mohamed)
