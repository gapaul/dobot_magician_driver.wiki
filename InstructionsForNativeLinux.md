#** Instructions for Native Linux and Dobot robot **#


1.Open terminal

2.
```
#!Text
sudo apt-get update && sudo apt-get upgrade
```
```
#!Text
cd ~/catkin_ws/src
```
```
#!Text
git clone https://timyanmuk@bitbucket.org/timym/dobot-robot-repository.git  

```
```
#!Text
cd ..
```
```
#!Text
catkin_make 

```
```
#!Text
source devel/setup.bash
```

##Setting up roscore ip address##

1.In new terminal type
```
#!Text
nano ~/.bashrc
```

2.Scroll to the bottom of the script and add the following lines

export ROS_HOSTNAME=localhost

export ROS_MASTER_URI=http://localhost:11311

3.Ctrl + x to exit

4.Y + enter

5.
```
#!Text
source ~/.bashrc
```

##Launching ros packages##

```
#!Text
roslaunch dobot_magician dobot_magician.launch
```
