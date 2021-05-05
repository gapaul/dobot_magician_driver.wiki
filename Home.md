# Introduction #

This guide will help you interface the Dobot Magician arm with Matlab using a PC running Linux or a SBC capable of running Linux such as a Raspberry Pi 3 b+ or an Upboard.
This driver is developed based on the following documentation provided by Shenzhen Yuejiang Technology Co.,Ltd:
- Dobot Communication Protocol
- Dobot Magician User Manual

Before using the robot, it is highly recommended that you refer to the Dobot User Guide for a brief summary about the robot itself.

![](media/flowchart.JPG)


## Option 1 Raspberry Pi or Single Board Computer ##

Go to

https://github.com/gapaul/dobot_magician_driver/wiki/Instructions-For-Raspberry-Pi-3-And-DobotRobot

for instruction on how to set up the Raspberry Pi 3 and connect to Windows or Mac.

## Option 2 Native Linux ##

To connect the Dobot robot to a native pc directly follow the instructions

at 
https://github.com/gapaul/dobot_magician_driver/wiki/Instructions-For-Native-Linux

## Matlab commands ##

Follow instructions at

https://github.com/gapaul/dobot_magician_driver/wiki/MATLAB-Example

to use Matlab to command the Dobot Magician robot

## Update the driver

To update the driver, please follow the below instructions.

1. Open terminal by Ctrl + Alt + T
2. Input the following commands:

```
cd catkin_ws/src/dobot_magician_driver
git checkout master
git pull
cd ..
cd ..
catkin_make
```