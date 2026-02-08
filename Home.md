# Welcome to the DOBOT Magician ROS Wiki!

## Installation Instructions

### 1. ROS 2 Jazzy Installation

Install **ROS 2 Jazzy** following the official Ubuntu documentation:

https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html

Make sure ROS 2 is properly installed before continuing.

---

### 2. Install Required Dependencies

Run the following commands to install all required ROS 2 packages:

```bash
sudo apt update
sudo apt install ros-jazzy-ros-gz -y
sudo apt install ros-jazzy-moveit -y
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers -y
sudo apt install ros-jazzy-joint-state-broadcaster -y
sudo apt install ros-jazzy-joint-trajectory-controller -y
sudo apt install ros-jazzy-ros-gz-image -y
sudo apt install ros-jazzy-image-view -y
```

---

### 3. Create Workspace and Clone Repository

Create a workspace directory and clone the DOBOT Magician repository:

```bash
mkdir dobot
cd dobot
git clone https://github.com/ecuador-robotics/DOBOT_Magician_ROS.git
```

---

### 4. Build and Source the Workspace

Build the workspace using colcon:

```bash
colcon build
```

After building, source the workspace:

```bash
source install/setup.bash
```

> **Note:** You must run `source install/setup.bash` every time you open a new terminal.

---

### 5. Run the Simulation

#### 5.1 Visualize the Robot in RViz

To visualize the robot model in RViz only:

```bash
ros2 launch my_robot_description display.launch.xml
```
![DOBOT Magician RViz Visualization](https://github.com/user-attachments/assets/e8a07f86-4c70-4d50-a1c8-5154105c0aef)
![DOBOT Magician RViz Visualization](https://github.com/user-attachments/assets/863ec045-79a2-4604-b328-f4f8db98e28a)


#### 5.2 Run the Simulation in Gazebo

To launch the robot simulation in Gazebo:

```bash
ros2 launch my_robot_description gazebo.launch.py
```
![DOBOT Magician Gazebo Visualization](https://github.com/user-attachments/assets/fde35d01-cec7-4ce3-8bbd-837fcf15d7ba)


---

### 6. Control the Robot Using MoveIt (Gazebo)

To control the robot in Gazebo using MoveIt, open **three terminals**.

#### Terminal 1 – Launch Gazebo

```bash
source install/setup.bash
ros2 launch my_robot_description gazebo.launch.py
```

#### Terminal 2 – Launch Controllers

```bash
source install/setup.bash
ros2 launch my_robot_controller controller.launch.py
```

#### Terminal 3 – Launch MoveIt

```bash
source install/setup.bash
ros2 launch my_robot_moveit moveit_launch.py
```

Once all three terminals are running, you can plan and execute robot motions using MoveIt inside Gazebo.
![DOBOT Magician Gazebo and MoveIt Visualization](https://github.com/user-attachments/assets/20d21d6c-2cec-41f5-a0c9-6302cd77c0a0)
![DOBOT Magician Gazebo and MoveIt Visualization](https://github.com/user-attachments/assets/69ed8096-812e-4653-a436-37672f0c236c)



### 7. Control the Robot Using Task Server (Python MoveIt API)
To control the robot using the task server with the Python MoveIt API, open **five terminals** and execute the commands in the following order:

#### Terminal 1 – Launch Gazebo
```bash
source install/setup.bash
ros2 launch my_robot_description gazebo.launch.py
```

#### Terminal 2 – Launch Controllers
```bash
source install/setup.bash
ros2 launch my_robot_controller controller.launch.py
```

#### Terminal 3 – Launch MoveIt
```bash
source install/setup.bash
ros2 launch my_robot_moveit moveit_launch.py
```

#### Terminal 4 – Launch Task Server
```bash
source install/setup.bash
ros2 launch my_robot_commander task_server.launch.py
```

#### Terminal 5 – Run Task Client
```bash
source install/setup.bash
ros2 run my_robot_commander task_client
```

Once all five terminals are running, the task client will communicate with the task server to execute predefined robot tasks using the MoveIt Python API.

---
## Notes
- Always source the workspace before running any ROS 2 command:
```bash
  source install/setup.bash
```
- Make sure all dependencies are correctly installed and close any running Gazebo instances before starting a new simulation.