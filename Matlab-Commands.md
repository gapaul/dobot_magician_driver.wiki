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

## Set Continuous Path Parameters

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
cpparamsmsg_.RealtimeTrack=0;
cpparamssvc_.call(cpparamsmsg_);
```
## Set Continuous Path Command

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
cpcmdmsg_.CpMode=1;
cpcmdsvc_.call(cpcmdmsg_);
```


## I/O Commands
Functions to use the Dobot's built-in I/O Ports


### I/O Multiplexing
The first thing you should do is to set the multiplexing state of the I/O Ports.
There are 20 I/O Ports, to know which one is which, please refer to page 29-32 of the Dobot's Manual.
You can download the manual [here](http://bit.do/DobotManual)

The I/O Multiplexing values are:
* 0 - IOFunctionDummy;  // 	Invalid
* 1 - IOFunctionDO;     // 	I/O output
* 2 - IOFunctionPWM;    // 	PWM output
* 3 - IOFunctionDI;     // 	I/O input
* 4 - IOFunctionADC;    // 	A/D input
* 5 - IOFunctionDIPU;   // 	Pull-up input
* 6 - IOFunctionDIPD    // 	Pull-down input

Setup the variables
```
iomuxsvc_ = rossvcclient('/dobot_magician/IO/set_multiplexing’);
iomuxmsg_ = rosmessage(iomuxsvc_);
```

Send command to dobot with address and multiplexing

```
iomuxmsg_.Address = 1;		% put the address here
iomuxmsg_.Multiplex = 3;	% put the multiplexing value here
iomuxsvc_.call(iomuxmsg_);
```


### I/O Digital Output
To set the digital output of an I/O port, you need to specify the address and the state (HIGH - 1, LOW - 0)
To know which of the ports support digital output and at what voltage level, please refer to page 29-32 of the Dobot's Manual.
You can download the manual [here](http://bit.do/DobotManual)

Setup the variables
```
iodosvc_ = rossvcclient('/dobot_magician/IO/set_digital_output’);
iodomsg_ = rosmessage(iodosvc_);
```

Send command to dobot with address and digital output level

```
iodomsg_.Address = 1;		% put the address here
iodomsg_.Level = 1;		% put the level here (HIGH - 1, LOW - 0)
iodosvc_.call(iodomsg_);
```


### I/O Pulse-Width Modulation (PWM) Output
To set the PWM output of an I/O port, you need to specify the address, the PWM frequency (10Hz - 1MH) and the duty-cycle (0-100)
To know which of the ports support PWM output and at what voltage level, please refer to page 29-32 of the Dobot's Manual.
You can download the manual [here](http://bit.do/DobotManual)

Setup the variables
```
iopwmsvc_ = rossvcclient('/dobot_magician/IO/set_pwm_output);
iopwmmsg_ = rosmessage(iopwmsvc_);
```

Send command to dobot with address, frequency and duty-cycle

```
iopwmmsg_.Address = 4;		% put the address here
iopwmmsg_.Frequency = 50;	% put the frequency here (10Hz - 1MH)
iopwmmsg_.Duty_cycle = 25;	% put the duty-cycle here (0-100)
iopwmsvc_.call(iopwmmsg_);
```


### I/O Digital Input
To get the digital input of an I/O port, you need to specify the address
To know which of the ports support digital input and at what voltage level, please refer to page 29-32 of the Dobot's Manual.
You can download the manual [here](http://bit.do/DobotManual)

Setup the variables
```
iodisvc_ = rossvcclient('/dobot_magician/IO/get_digital_input’);
iodimsg_ = rosmessage(iodisvc_);
```

Send command to dobot with address and read the returning level

```
iodimsg_.Address = 1;		% put the address here
iodiresp = iodisvc_.call(iodimsg_,'Timeout',3); % calling the service and storing the response
level = iodiresp.Level;		% extracting the level we are trying to get
```


### I/O Analog Input
To get the analog input of an I/O port, you need to specify the address
To know which of the ports support analog input and at what voltage level, please refer to page 29-32 of the Dobot's Manual.
You can download the manual [here](http://bit.do/DobotManual)

Setup the variables
```
ioadcsvc_ = rossvcclient('/dobot_magician/IO/get_digital_input’);
ioadcmsg_ = rosmessage(ioadcsvc_);
```

Send command to dobot with address and read the returning level

```
ioadcmsg_.Address = 1;		% put the address here
ioadcresp = ioadcsvc_.call(ioadcmsg_,'Timeout',3); % calling the service and storing the response
value = ioadcresp.Value;	% extracting the analog (ADC) value we are trying to get
```

***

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
