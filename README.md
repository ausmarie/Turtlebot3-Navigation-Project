<p align="center">
  <a href="https://vimeo.com/user242059085">
    <img src="https://img.shields.io/badge/WATCH_DEMO-000000?style=for-the-badge&logo=vimeo&logoColor=1AB7EA" alt="Watch Demo on Vimeo" />
  </a>
</p>


# 🐢 Turtlebot3 Navigation Project: ROS 2 Jazzy & Gazebo Harmonic

Welcome to the **Turtlebot3 Burger Navigation Project**! This repository provides a complete implementation of autonomous robotics workflows, including **Slam-based Mapping**, **AMCL Localization**, and **Nav2 Path Planning**.

Built for the latest **ROS 2 Jazzy Jalisco** and **Gazebo Harmonic**, this project leverages industry-standard tools like Google Cartographer and the Nav2 stack to bring a Turtlebot3 Burger to life in a simulated environment.

---

## 🛠️ Prerequisites & Installation

Ensure you are running **Ubuntu 24.04 LTS**. Follow the steps below to set up your environment:

### 1. Install ROS 2 Jazzy

Follow the official [Debian Installation Guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).

### 2. Install Gazebo Harmonic & ROS-GZ Bridge

```bash
# Install Gazebo Harmonic
sudo apt install ros-jazzy-gz-* ros-jazzy-gz-sim*
# Follow official Gazebo docs for additional dependencies:
# https://gazebosim.org/docs/harmonic/install_ubuntu/

```

### 3. Install Dependencies

```bash
sudo apt update
sudo apt install ros-jazzy-dynamixel-sdk \
                 ros-jazzy-dynamixel-sdk-custom-interfaces \
                 ros-jazzy-cartographer-ros \
                 ros-jazzy-cartographer \
                 ros-jazzy-nav2-map-server

```

---

## 🚀 Workspace Setup

Run these commands to clone the repository and organize your workspace:

```bash
# Create Workspace
mkdir -p ~/turtlebot3_ws/src
cd ~

# Clone and Move Files
git clone https://github.com/MohamedAliZouariEng/Turtlebot3-Navigation-Project.git
mv Turtlebot3-Navigation-Project/* ~/turtlebot3_ws/src/
rm -rf Turtlebot3-Navigation-Project

# Build the Project
cd ~/turtlebot3_ws
colcon build
source install/setup.bash

# Set Robot Model
export TURTLEBOT3_MODEL=burger
echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc

```

---

## 🕹️ Task 1: Mapping (SLAM)

Create an occupancy grid map using **Google Cartographer**.

1. **Launch Simulation:**
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

```


2. **Start Cartographer & RViz:**
```bash
# Terminal 2: Visualization
rviz2 -d ~/turtlebot3_ws/src/mapper_rviz_config.rviz

# Terminal 3: SLAM Node
ros2 launch cartographer_slam cartographer.launch.py

```


3. **Teleoperate:** Use your keyboard to drive the robot and fill the map.
```bash
ros2 run turtlebot3_teleop teleop_keyboard

```


4. **Save the Map:**
```bash
cd ~/turtlebot3_ws/src/cartographer_slam/config
ros2 run nav2_map_server map_saver_cli -f my_cool_map

```



---

## 📍 Task 2: Localization

Identify the robot's pose within a known map using **AMCL (Adaptive Monte-Carlo Localization)**.

1. **Launch Localization:**
```bash
# Terminal 1: RViz
rviz2 -d ~/turtlebot3_ws/src/localizer_rviz_config.rviz

# Terminal 2: Localization Server
ros2 launch localization_server localization.launch.py

```



> **Note:** Use the "2D Pose Estimate" button in RViz to help the particle filter converge if the initial position is incorrect.

---

## 🧭 Task 3: Path Planning & Navigation

Navigate autonomously from Point A to Point B while avoiding obstacles.

1. **Integrated Navigation:**
```bash
# Launch the full Nav2 stack
ros2 launch path_planner_server navigation.launch.py

# Launch RViz for Path Planning
rviz2 -d ~/turtlebot3_ws/src/pathplanning_rviz_config.rviz

```


2. **Execution:** Click **"Nav2 Goal"** in RViz and select a destination on the map. Watch the Turtlebot3 plan a trajectory and move safely!

---

## 📂 Project Structure

* `turtlebot3_gazebo`: World files and simulation launch scripts.
* `cartographer_slam`: SLAM configuration and tuning parameters.
* `localization_server`: AMCL and Map Server configurations.
* `path_planner_server`: Nav2 controllers, planners, and recovery behaviors.

---

### 🤝 Contributing

Feel free to fork this project, report issues, or submit pull requests to improve the navigation parameters!
