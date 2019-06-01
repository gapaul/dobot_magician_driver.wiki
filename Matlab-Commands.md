# Control Dobot from Matlab #

## Please read before controlling the robot: ##

Sending commands through MATLAB when connected to the physical Dobot should result in movement. Ensure adequate signage is used, the environment is clear of obstacles, and personnel within the surrounding area are notified of your intentions.

Using equipment without proper training may result in injury.

Modifying software or hardware may result in damage to equipment.

Check target trajectory in simulation before moving to ensure no collisions.

Ensure you are connected to the ROS Master otherwise you will be unable to create the messages.

## Setup Initialisation
For raspberry pi with ubiquity os 
```
rosinit('http://10.42.0.1:11311')
```

For native linux pc
```
rosinit('http://localhost:11311')
```

# SERVICES #

## Set the Cartesian Position of the end effector ##

Setup Variables

```
cartsvc_ = rossvcclient('/dobot_magician/PTP/set_cartesian_pos');
cartmsg_ = rosmessage(cartsvc_);
```

create and populate service request (x,y,z,r, all in metres)

```
cartmsg_.TargetPoints=[0.2,0.1,-0.02,0];
cartsvc_.call(cartmsg_)
```


## Set Joint Angles

Setup Variables

```
jangsvc_ = rossvcclient('/dobot_magician/PTP/set_joint_angles');
jangmsg_ = rosmessage(jangsvc_);
```

Send robot to joint positions (in radians)

```
jangmsg_.TargetPoints = [ -0.2, 0.8, 0.6, -0.4 ];
jangsvc_.call(jangmsg_);
```

## Set Gripper

Setup Variables

```
grippersvc_ = rossvcclient('/dobot_magician/end_effector/set_gripper');
grippermsg_ = rosmessage(grippersvc_);
```

Send command to dobot

```
grippermsg_.IsEndEffectorEnabled=1;
grippermsg_.EndEffectorState=1;
grippersvc_.call(grippermsg_);

```
## Set Suction Cup

Setup Variables

```
suctioncupsvc_ = rossvcclient('/dobot_magician/end_effector/set_suction_cup');
suctioncupmsg_ = rosmessage(suctioncupsvc_);
```

Send command to dobot

```
suctioncupmsg_.IsEndEffectorEnabled=1;
suctioncupmsg_.EndEffectorState=1;
suctioncupsvc_.call(suctioncupmsg_);

```

## Set EMotor

Function turns the stepper motor on either the conveyor belt, linear rail or the   extruder stepper motor

Setup Variables

```
emotorsvc_ = rossvcclient('/dobot_magician/EIO/set_eMotor');
emotormsg_ = rosmessage(emotorsvc_);
```

Send command to dobot
* index: sets which stepper port to control (0-stepper1 1-stepper2)
* is_enabled: sets whether to turn on or turn off the stepper motor (0-0ff 1-on) 
* speed: sets the speed of the motor  (+ values clockwise, - values counterclockwise)

```
emotormsg_.Index=0;
emotormsg_.IsEnabled=0;
emotormsg_.Speed=-10000;
emotorsvc_.call(emotormsg_);

```

## Set Continuous Path Commands

Function sets the Continuous Path Parameters

Setup Variables

```
cpparamssvc_ = rossvcclient('/dobot_magician/CP/set_cp_params’);
cpparamsmsg_ = rosmessage(cpparamssvc_);
```

Set CP Parameters (planAcc, junctionVel, acc or period based on realtimeTrack)
* planAcc: Maximum planned acceleration
* juntionVel: Maximum junction velocity
* acc: Maximum actual acceleration; used in non-real-time mode only
* period: Interpolation period; used in real time mode only
* realtimeTrack: 0 for non-real-time mode; 1 for real-time mode

Send command to dobot

```
cpparamsmsg_.CPParams=[planAcc,junctionVel,acc];
cpparamsmsg_.realtimeTrack=0;
cpparamssvc_.call(cpparamsmsg_);
```
## Set Continuous Path Parameters

Function controls the dobot to move based on a given trajectory

Setup Variables

```
cpcmdsvc_ = rossvcclient('/dobot_magician/CP/set_cp_cmd’);
cpcmdmsg_ = rosmessage(cpcmdsvc_);
```

Set CP Mode
* cpMode: 0 for Relative Mode, 1 for Absolute Mode

Set CP Trajectory (x,y,z,velocity)
* x,y,z: Relative Mode - Cartesian Increment; Absolute Mode - Cartesian Coordinates
* velocity

Send command to dobot

```
cpcmdmsg_.CPCmd=[x,y,z,velocity];
cpcmdmsg_.cpMode=1;
cpcmdsvc_.call(cpcmdmsg_);
```

## Create a subscriber to view the current state of each joint ##

Setup Variables

```
sub = rossubscriber('/dobot_magician/joint_states');
pause(1);
%receive and print latest state message
disp 'Receiving and printing latest state message ...'
statemsg_ = receive(sub,10); %timeout after 10 seconds
disp (statemsg_.Position)
```
