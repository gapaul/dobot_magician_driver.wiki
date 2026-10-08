# Instructions for raspberry pi 3 B+ and Dobot robot

## Setting up host computer

Download latest ubiquity at <https://downloads.ubiquityrobotics.com/pi.html>

![](media/f0b9874d6b49f668e267e67f41692775.png)

Download and install balenaEtcher at <https://www.balena.io/etcher/>

![](media/a1f09927f1d9347621975a9e26502690.png)


Insert micro sd card into host windows computer either using a usb sd card
reader or a micro sd adapter.

![](media/aaddfa25296efdcfd79b7d0a0d223b56.jpg) ![](media/70ed07561c4dad1acf8a73a87332c969.jpg)

1. Run balenaEtcher

2. Browse and select the ubiquity image

![](media/b879a16a1b944dabbdc0f7424df6b3d9.png) ![](media/8fc301d480df28f73b2e055441376ce4.png)

3. Make sure the correct sd card is selected

![](media/5ebbd6f1c1d58e3643711e15d802c3d0.png)

4. Click flash and wait for the process to complete

![](media/d6db4b5afb4372df56b0d5e7ff010b88.png)

5. Download PuTTY at <https://www.putty.org/> and install

![](media/cd4462ccccfe0f4b4aefd609e83ad253.png)

![](media/cc5851ad1edb957690dfa9b90fbc8923.png)

## Setting up raspberry pi

1. Remove sd card from host computer and insert into raspberry pi

2. Connect the raspberry pi to monitor, ethernet, keyboard and mouse

3. Attach power to raspberry pi

![https://scontent.fcbr1-1.fna.fbcdn.net/v/t1.15752-9/57221278_837086896623882_6403948125559455744_n.jpg?_nc_cat=106&_nc_ht=scontent.fcbr1-1.fna&oh=5eaef95f62029c25f411eeb13603e259&oe=5D35D896](media/12c2379ec5b5235f369142dc9bf4eb0f.jpg)

Login using user name *Ubuntu User* and password *ubuntu*

![https://scontent.fcbr1-1.fna.fbcdn.net/v/t1.15752-9/56400429_307961279901267_5503730977546960896_n.jpg?_nc_cat=111&_nc_ht=scontent.fcbr1-1.fna&oh=6b33c70f3fa37aa7ad52e6de8f21d372&oe=5D4594F0](media/2fdd5ba8180881aeff055d6f304b7f98.jpg)

## Installing drivers and ros packages to raspberry pi
NOTE: If at any point the Pi freezes (as in you cannot move the mouse on the screen and the commands are stuck) then pull the power cord out and plug it in again. The problem is that the Pi ran out of RAM. This can happen if the internet browser is open while you are trying to build. 

1. Open lxterminal
2. Install libserial
```
sudo apt install g++ git autogen autoconf build-essential cmake graphviz \
                 libboost-dev libboost-test-dev libgtest-dev libtool \
                 python3-sip-dev doxygen python3-sphinx pkg-config \
                 python3-sphinx-rtd-theme
```
```
git clone https://github.com/crayzeewulf/libserial
cd libserial
sudo ./compile.sh
cd build
sudo make install
```
```
sudo apt install -y libserialport0 libusb-1.0-0-dev
```
```
cd
cd ~/catkin_ws/src
```
```
git clone https://github.com/gapaul/dobot_magician_driver.git
```
```
cd ..
```
```
catkin_make -j1
```
```
source devel/setup.bash
```
## Setting up udev rules

```
sudo cp -i  ~/catkin_ws/src/dobot_magician_driver/supporting/43-dobot_magician.rules /etc/udev/rules.d
```

## Setting up raspberry pi roscore ip address

1. In new terminal type
```
nano ~/.bashrc
```
2. Scroll to the bottom of the script and add the following lines

export ROS_HOSTNAME=10.42.0.1

export ROS_MASTER_URI=http://10.42.0.1:11311

1. Ctrl + x to exit

2. Y + enter

## Shutdown and disconnect the hdmi cable, mouse and keyboard


## Connecting windows pc to raspberry pi via wifi

1. Click on network icon keep note of the ubiquityrobot wifi name (Use the Raspberry Pis labelled "S&C")

2. On host windows computer connect to ubiquityrobot wifi connection with wifi
    password *robotseverywhere*

![](media/e3b8833b96bdf279114c0ae23a45c696.png)

3. Load putty

4. Select SSH and type ip address 10.42.0.1 Ensure the port number is set to 22

5. Login as ubuntu

6. Password ubuntu

![](media/32ac15dc01d0e945aedb839c830376c7.png)

7. In ssh terminal type
```
cd ~/catkin_ws
source ~/catkin_ws/devel/setup.bash
export ROS_HOSTNAME=10.42.0.1
export ROS_MASTER_URI=http://10.42.0.1:11311
export ROS_IP=10.42.0.1
roslaunch dobot_magician_driver dobot_magician.launch
```

If you are running into problems with your USB connection, either because of system permission, or LibSerial unable open the usb connection, you may want to try this command WITH YOUR USB CABLE CONNECTED:
```
sudo chown ubuntu /dev/ttyUSB0
```


