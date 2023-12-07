See https://github.com/BCLab-UNM/SwarmieOS/blob/humble/misc/playbook_humble.yaml

Assume a full Humble Desktop install: 
i.e.
```bash
sudo apt install ros-humble-desktop-full
```

# Camera
## install
## run the camera
`ros2 launch realsense2_camera rs_launch.py depth_module.profile:=640x480x30`

# Arm
https://www.trossenrobotics.com/pincherx-100-robot-arm.aspx

### @TODO Carter need to clean this up, just wanted to put all the basic components here  

http://docs.trossenrobotics.com/interbotix_xsarms_docs/ros_interface/ros2/software_setup.html

`sudo apt install python3-serial ros-humble-realsense2-camera ros-humble-dynamixel-sdk ros-humble-ros2-control ros-humble-ros2-control-test-assets ros-humble-graph-msgs ros-humble-rviz-visual-tools ros-humble-hardware-interface ros-humble-moveit ros-humble-tf-transformations ros-humble-joint-trajectory-controller python3-rosdep python3-colcon-common-extensions python3-colcon-clean ros-humble-apriltag ros-humble-moveit-visual-tools`

`pip install modern_robotics`

monica_arm


`sudo pip3 install transforms3d`

`sudo pip3 install modern_robotics`

```bash
git clone git@github.com:Interbotix/interbotix_ros_manipulators.git
cd interbotix_ros_manipulators/
chmod +x interbotix_ros_xsarms/install/amd64/xsarm_amd64_install.sh
## @NOTE they have an autoremove call this can break your system if some package has been marked for removal that something might still need to use but is not properly listed as a dependency so if you are worried about that remove that line
./interbotix_ros_xsarms/install/amd64/xsarm_amd64_install.sh -d humble
```

```bash
cd /home/$USER/interbotix_ws/
colcon build 
source ~/interbotix_ws/install/setup.bash
```

```bash
source /opt/ros/humble/setup.bash
source ~/interbotix_ws/install/local_setup.bash
cd /home/$USER/SwarmieOS/src/interbotix_ros_manipulators/interbotix_ros_xsarms/examples/interbotix_xsarm_joy/
ros2 launch ./launch/xsarm_joy.launch.py robot_model:=px100 controller:=xbox360
```

### newer instructions

### Start the arm
```
cd interbotix_ws/
source ./install/setup.bash
ros2 launch interbotix_xsarm_ros_control xsarm_ros_control.launch.py robot_model:=px100 robot_name:=monica_arm
```

### Unlock the arm
`ros2 service call /monica_arm/torque_enable interbotix_xs_msgs/srv/TorqueEnable "{cmd_type: 'group', name: 'all', enable: false}"`

### Lock the arm
`ros2 service call /monica_arm/torque_enable interbotix_xs_msgs/srv/TorqueEnable "{cmd_type: 'group', name: 'all', enable: true}"`

in the case of the other robot monica_arm -> ross_arm

## On the leader robot
```
cd MARIAM/src/demos
python3 SineMoveBase.py
```

## On the follower robot
```
cd MARIAM/src/demos
python3 offsetMoveBase.py
```