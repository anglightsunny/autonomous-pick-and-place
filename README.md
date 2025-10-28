# TurtleBot3 Autonomous Navigation and Manipulation

A complete robotic pipeline using TurtleBot3 Waffle Pi with OpenManipulator X and ROS2 Humble for autonomous navigation, object detection, and manipulation.

![TurtleBot3](Images/Turtlebot3.jpeg)


## Project Overview

This project implements an autonomous robotic system that can:
- **Explore** unknown indoor environments using SLAM
- **Navigate** autonomously to goal positions
- **Detect** objects by shape and color using YOLO
- **Localize** objects in 3D using sensor fusion (LiDAR + camera)
- **Pick** objects using the OpenManipulator X arm
- **Place** objects at predefined locations

## Hardware Requirements

- **TurtleBot3 Waffle Pi** with:
  - 2D LiDAR sensor (LDS-02)
  - RGB camera (Raspberry Pi Camera Module v2)
  - OpenManipulator X robotic arm
  - Raspberry Pi 4B (4GB RAM recommended)
- **Remote PC** (Ubuntu 22.04) for development and monitoring

## Software Requirements

- **OS**: Ubuntu 22.04 LTS
- **ROS**: ROS2 Humble Hawksbill
- **Python**: 3.10+
- **Additional Dependencies**:
  - `cartographer_ros`
  - `navigation2`
  - `moveit2`
  - `turtlebot3` & `turtlebot3_manipulation`

---

## Installation [Remote PC]

### 1. Install Dependent ROS 2 Packages

Open a terminal on the **Remote PC** (`Ctrl+Alt+T`) and run:
```bash
# Install Gazebo
sudo apt install ros-humble-gazebo-*

# Install Cartographer (for SLAM)
sudo apt install ros-humble-cartographer
sudo apt install ros-humble-cartographer-ros

# Install Navigation2 Stack
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
```

### 2. Install TurtleBot3 Packages

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/turtlebot3_ws/src
cd ~/turtlebot3_ws/src/

# Clone required packages
git clone -b humble https://github.com/ROBOTIS-GIT/DynamixelSDK.git
git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git
git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3.git

# Install dependencies
sudo apt install python3-colcon-common-extensions
sudo apt install ros-humble-dynamixel-sdk ros-humble-ros2-control \
                 ros-humble-ros2-controllers ros-humble-gripper-controllers \
                 ros-humble-moveit*

# Clone the manipulation packages
git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3_manipulation.git

# Build the workspace
cd ~/turtlebot3_ws
colcon build --symlink-install

# Source the workspace
echo 'source ~/turtlebot3_ws/install/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

### 3. Add the package `tb3_autonomous_pick_place` to src

Clone this repository and copy the relevant folder:
```bash
# Clone the group repository (separately, outside the workspace)
cd ~
git clone https://github.tik.uni-stuttgart.de/IAS-ROSLab/Group_2.git

# Copy the specific task directory into your workspace
cp -r ~/Group_2/main/main_task/tb3_autonomous_pick_place ~/turtlebot3_ws/src/

cd ~/turtlebot3_ws/
# Build and source the workspace
colcon build --symlink-install
source install/setup.bash
```

### 4. Environment Configuration
Configure environment variables on the Remote PC:
```bash
echo 'export ROS_DOMAIN_ID=30 #TURTLEBOT3' >> ~/.bashrc
echo 'export RMW_IMPLEMENTATION=rmw_fastrtps_cpp' >> ~/.bashrc
echo 'export TURTLEBOT3_MODEL=waffle_pi' >> ~/.bashrc
echo 'source /usr/share/gazebo/setup.sh' >> ~/.bashrc
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

### Project Directory Structure
```bash

turtlebot3_ws/
├── src/
│   ├── turtlebot3/                 
│   ├── turtlebot3_msgs/           
│   ├── turtlebot3_manipulation/   
│   ├── DynamixelSDK/              
│   └── tb3_autonomous_pick_place/              
├── install/
└── build/

```
---
## TurtleBot3 SBC Setup [Raspberry Pi]

### 1. Connect via SSH from Remote PC
```bash
ssh ubuntu@<IP_ADDRESS_OF_TURTLEBOT3>
```
### 2. Install ROS 2 Manipulation Packages

Follow official SBC setup instructions:
📄 https://emanual.robotis.com/docs/en/platform/turtlebot3/sbc_setup/#sbc-setup
```bash
sudo apt update
sudo apt install ros-humble-hardware-interface ros-humble-xacro \
                 ros-humble-ros2-control ros-humble-ros2-controllers \
                 ros-humble-gripper-controllers

# Setup workspace
source /opt/ros/humble/setup.bash
mkdir -p ~/turtlebot3_ws/src
cd ~/turtlebot3_ws/src/
git clone -b humble https://github.com/ROBOTIS-GIT/turtlebot3_manipulation.git

cd ~/turtlebot3_ws
colcon build --symlink-install
```

### 3. Configure Environment Variables
```bash
echo 'export ROS_DOMAIN_ID=30 #TURTLEBOT3' >> ~/.bashrc
echo 'export RMW_IMPLEMENTATION=rmw_fastrtps_cpp' >> ~/.bashrc
echo 'export TURTLEBOT3_MODEL=waffle_pi' >> ~/.bashrc
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
source ~/.bashrc
```
---
## Launch Sequence

### **[SBC - Raspberry Pi]**

Launch all the files in separate terminals.

#### Terminal 1: Hardware Bringup
```bash
ros2 launch turtlebot3_manipulation_bringup hardware.launch.py
```
**Purpose**: Initializes the TurtleBot3 hardware interface including the LiDAR sensor, motors, and OpenManipulator X arm. This launch file brings up all the necessary hardware drivers and controllers.

#### Terminal 2: Camera Node
```bash
ros2 run v4l2_camera v4l2_camera_node
```
**Purpose**: Starts the RGB camera node that publishes image data from the Raspberry Pi Camera Module v2. This is essential for object detection and visual perception tasks.

### **[Remote PC]**

#### Terminal 1: MoveIt Configuration
```bash
ros2 launch turtlebot3_manipulation_moveit_config moveit_core.launch.py
```
**Purpose**: Launches the MoveIt motion planning framework for the OpenManipulator X arm. This provides inverse kinematics, path planning, and collision detection capabilities for manipulation tasks.

#### Terminal 2: SLAM (Cartographer)
```bash
ros2 launch turtlebot3_cartographer cartographer.launch.py
```
**Purpose**: Starts the Cartographer SLAM algorithm for simultaneous localization and mapping. This creates a map of the unknown environment while tracking the robot's position within it.

#### Terminal 3: Navigation Stack
```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py
```
**Purpose**: Launches the Navigation2 stack which handles autonomous navigation, path planning, and obstacle avoidance. This enables the robot to move to goal positions safely.

#### Terminal 4: Frontier Exploration
```bash
ros2 run tb3_autonomous_pick_place frontier_node
```
**Purpose**: Runs the frontier-based exploration algorithm that automatically discovers and explores unknown areas of the environment. The robot will systematically explore the space until the entire accessible area is mapped.

#### Terminal 5: Main Task Nodes
```bash
ros2 launch tb3_autonomous_pick_place nodes.launch.py
```
**Purpose**: Launches the **detector_node** (Object Detection), **fusion_node** (Sensor Fusion), **compute_ik_node** (Joint Position Calculation), and **move_to_pose_node** (Pick and Place operations). This brings up the complete autonomous manipulation pipeline.

---

## Operation Workflow

### 1. Autonomous Map Generation & Navigation
After launching all the above nodes, the robot will automatically begin exploring the environment using the frontier exploration algorithm. The system will publish the `/exploration_complete` flag once the mapping process is finished. 

**User Actions Required**:
- Monitor the exploration progress in RViz
- Once exploration is complete, stop the cartographer and use the generated map in RViz to:
  - **Set Initial Pose**: Click "2D Pose Estimate" and set the robot's current position.
  - **Set Goal Position**: Click "2D Nav Goal" to specify the target location near objects of interest.
- The TurtleBot will autonomously navigate to the specified goal position.

### 2. Object Detection & 3D Localization
Once the `/exploration_complete` flag is published and the TurtleBot reaches the desired goal position near target objects, initiate object detection by specifying the target color:

#### Terminal 6: Target Color Selection
```bash
ros2 topic pub /target_color std_msgs/msg/String "{data: 'red'}" --once
```
**Purpose**: Publishes the target object color to the detection system. Replace 'red' with your desired target color. This command activates the object detection pipeline for the specified color.

**Valid Colors**: 
- `red`
- `blue` 
- `white`

**Detection Process**:
After publishing the target color, the system will:
1. **Detect** objects of the specified color using YOLO neural network and camera data.
2. **Localize** object positions in 3D space using sensor fusion (LiDAR + camera).
3. **Publish** 3D coordinates to the manipulation pipeline for inverse kinematics calculation.

#### Terminal 7: Visualisation
```bash
rqt 
```
Rqt Image Viewer can be used to visualize the camera images and detections.

### 3. Object Manipulation & Placement
Upon receiving the 3D coordinates from the detection system, the manipulation pipeline executes:

**Pick Phase**:
1. **Compute** optimal joint positions using inverse kinematics (`compute_ik_node`)
2. **Execute** pick motion using the OpenManipulator X arm (`move_to_pose_node`)
3. **Verify** successful object grasping through gripper feedback

**Place Phase**:
1. **Navigate** to drop-off location using the generated map in RViz:
   - Use "2D Nav Goal" to specify the placement destination.
   - TurtleBot autonomously drives to the target location.
2. **Execute** place motion at the predefined drop-off coordinates.
3. **Release** object and return arm to home position.

For more details, refer to the slides.

**Manual Intervention Points**:
- Stop Cartographer once mapping is done.
- Set goal positions for both object pickup and drop-off locations via RViz.
- Monitor manipulation progress and intervene if objects are not detected properly.
- Repeat the color selection process for different colored objects as needed.

---

## Troubleshooting

- Ensure all terminals remain open during operation.
- Check network connectivity between Remote PC and TurtleBot3.
- Verify camera is properly connected and publishing images.
- Monitor ROS topics using `ros2 topic list` and `ros2 topic echo`
- Check TF tree for coordinate frame issues: `ros2 run tf2_tools view_frames`

---

## References

TurtleBot3 Manual: https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/

ROS 2 (Humble) Documentation: https://docs.ros.org/en/humble/

YOLO Object Detection: https://docs.ultralytics.com/models/yolov8/

OpenCV Documentation: https://docs.opencv.org/

Navigation2 Documentation:https://docs.nav2.org/tutorials/index.html

MoveIt 2 Documentation:https://moveit.picknik.ai/main/index.html

Sensor Fusion: Multiple View Geometry in Computer Vision – Hartley & Zisserman (2nd Edition)

Autonomous Mapping:https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/
