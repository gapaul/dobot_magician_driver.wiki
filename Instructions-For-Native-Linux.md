# ﻿Instructions for Native Linux and Dobot robot
## Prerequisites
1. linux pc preferably ubuntu 16.04

2. install ros kinetic follow instructions at http://wiki.ros.org/kinetic/Installation/Ubuntu

3. create catkin_ws follow instructions at http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment

4. Install libserial
```
sudo apt install libserial-dev
```

## Install Package

1. Open terminal

2. Input the following commands
```
sudo apt-get update && sudo apt-get upgrade
```
```
cd ~/catkin_ws/src
```
```
git clone https://github.com/gapaul/dobot_magician_driver.git

```
```
cd dobot_magician_driver/
```
```
git checkout devel
```
```
cd ..
```
```
catkin_make 
```
```
source devel/setup.bash
```

## Setting up roscore ip address

1. In new terminal type
```
nano ~/.bashrc
```

2. Scroll to the bottom of the script and add the following lines

export ROS_HOSTNAME=localhost

export ROS_MASTER_URI=http://localhost:11311

3. Ctrl + x to exit

4. Y + enter

5.
```
source ~/.bashrc
```
## Setting up udev rules

```
sudo cp -i  ~/catkin_ws/src/dobot_magician_driver/supporting/43-dobot_magician.rules /etc/udev/rules.d
```
## Launching ros packages
```
roslaunch dobot_magician_driver dobot_magician.launch
```
