# 🤖 Autonomous Navigation using ROS 2 (Nav2) & TurtleBot3

This project demonstrates autonomous point-to-point navigation using the ROS 2 Navigation2 (Nav2) stack with TurtleBot3 in Gazebo simulation.

## 🚀 Features
- Map-based localization using AMCL
- Autonomous path planning and execution
- Obstacle avoidance using costmaps
- Goal navigation via RViz

## 🛠 Tools & Technologies
- ROS 2 (Humble)
- Nav2 Stack
- TurtleBot3
- Gazebo
- RViz2

## 📍 How to Run

### 1. Launch TurtleBot3 Gazebo
```bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

2. Start Navigation2
ros2 launch turtlebot3_navigation2 navigation2.launch.py map:=maps/my_map.yaml

3. Send Goal

Open RViz

Use Nav2 Goal tool

Click and drag to set goal pose
