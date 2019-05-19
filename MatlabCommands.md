# Control Dobot from Matlab #

## Please read before controlling the robot: ##

Sending commands through MATLAB when connected to the physical Dobot should result in movement. Ensure adequate signage is used, the environment is clear of obstacles, and personnel within the surrounding area are notified of your intentions.

Using equipment without proper training may result in injury.

Modifying software or hardware may result in damage to equipment.

Check target trajectory in simulation before moving to ensure no collisions.

Ensure you are connected to the ROS Master otherwise you will be unable to create the messages.

## Setup Initialisation ##
For raspberry pi 
```
#!Text
rosinit('http://10.42.0.1:11311')
```

For upboard
```
#!Text
rosinit('http://ip_address_of_upboard:11311')
```

For native linux pc
```
#!Text
rosinit('http://localhost:11311')
```

# SERVICES #

## Set the Cartesian Position of the end effector ##

Setup Variables

```
#!Text

dobot_cartesian_pos_client = rossvcclient('/dobot_magician/cart_pos');
dobot_cartesian_pos_msg = rosmessage(dobot_cartesian_pos_client);
```

Send robot to cartesian position (in metres)

```
#!Text

dobot_cartesian_pos_msg.Pos.X = 0.2;
dobot_cartesian_pos_msg.Pos.Y = 0.1;
dobot_cartesian_pos_msg.Pos.Z = -0.02;
dobot_cartesian_pos_client.call(dobot_cartesian_pos_msg);
```


## Set Joint Angles ##

Setup Variables

```
#!Text

dobot_joint_angles_client = rossvcclient('/dobot_magician/joint_angs')
dobot_joint_angles_msg = rosmessage(dobot_joint_angles_client);
```

Send robot to joint positions (in radians)

```
#!Text

dobot_joint_angles_msg.JointAngles = [-0.2, 0.8, 0.6, -0.4]; 
dobot_joint_angles_client.call(dobot_joint_angles_msg);
```

## Set the home position ##

Setup Variables

```
#!Text

dobot_home_client = rossvcclient('/dobot_magician/home')
dobot_home_msg = rosmessage(dobot_home_client);
```

Send go home command

```
#!Text

% set home cartesian postions
homemsg_.Pos.X = 0.2;
homemsg_.Pos.Y = 0.0;
homemsg_.Pos.Z = 0.0;
homesvc_.call(homemsg_);% send message
```



## Turn on the compressor ##

Setup Variables

```
#!Text

airsvc_ = rossvcclient('/dobot_magician/air');
airmsg_ = rosmessage(airsvc_);
```

Send command to dobot

```
#!Text

airmsg_.CtrlEnable=1;% turn pump on
airmsg_.Gripped=0;% 0 for compressor
airsvc_.call(airmsg_);% send message

```
## Turn on the suction pump ##

Setup Variables

```
#!Text

airsvc_ = rossvcclient('/dobot_magician/air');
airmsg_ = rosmessage(airsvc_);
```

## Turn off the suction pump/compressor##

Setup Variables

```
#!Text

airsvc_ = rossvcclient('/dobot_magician/air');
airmsg_ = rosmessage(airsvc_);
```


Send command to dobot

```
#!Text

airmsg_.CtrlEnable=0;% turn pump off
airmsg_.Gripped=1;% 1 or 0 works
airsvc_.call(airmsg_);% send message

```


## Create a subscriber to view the current state of each joint ##

Setup Variables

```
#!Text
sub = rossubscriber('/dobot_magician/state');
pause(1);
%receive and print latest state message
disp 'Receiving and printing latest state message ...'
statemsg_ = receive(sub,10); %timeout after 10 seconds
% display dobot's states
disp (statemsg_.Pos.X) %display position x
disp (statemsg_.Pos.Y) %display position y
disp (statemsg_.Pos.Z) %display position z
disp (statemsg_.JointAngles) %display joint angles of arm
disp (statemsg_.Pump) %display state of pump/air compressor

```

## Turn the stepper motor on##

Setup Variables

```
#!Text

steppersvc_ = rossvcclient('/dobot_magician/stepper');
steppermsg_ = rosmessage(steppersvc_);
```


Send command to dobot

```
#!Text

steppermsg_.StepperSel=0;% choose which peripheral output stepper is present at ie (0=stepper1 or 1=stepper2 port)
steppermsg_.Speed=5000;% choose speed (pulses/sec) of stepper motor -ve values is clockwise, +ve values is counter clockwise 
steppersvc_.call(steppermsg_);% send message

```

## Turn the stepper motor off##

Setup Variables

```
#!Text

steppersvc_ = rossvcclient('/dobot_magician/stepper');
steppermsg_ = rosmessage(steppersvc_);
```


Send command to dobot

```
#!Text

steppermsg_.Speed=0;% choose speed (pulses/sec) of stepper motor -ve values is clockwise, +ve values is counter clockwise 
steppersvc_.call(steppermsg_);% send message

```

## Move conveyor belt at a certain distance##

Setup Variables

```
#!Text

conveyorsvc_ = rossvcclient('/dobot_magician/conveyor');
conveyormsg_ = rosmessage(conveyorsvc_);
```


Send command to dobot

```
#!Text
conveyormsg_.StepperSel=0;% choose which peripheral output stepper is present at ie (0 is for stepper1 or 1 is for stepper2 port)
conveyormsg_.Speed=-5000;% choose speed (pulses/sec) of conveyor belt stepper motor, -ve values is right and +ve values is left, min speed is -20000 pulses/sec and max speed is 20000 pulses/sec   
conveyormsg_.Distance=100;% distance of travel in mm
conveyorsvc_.call(conveyormsg_);% send message

```
## Move linear rail at a certain distance##
Setup Variables
```
#!Text

linear_rail_svc_ = rossvcclient('/dobot_magician/linear_rail');
linear_rail_msg_ = rosmessage(linear_rail_svc_);
```

Send command to dobot

```
#!Text
linear_rail_msg_.StepperSel=0;% choose which peripheral output stepper is present at ie (0 is for stepper1 or 1 is for stepper2 port)
linear_rail_msg_.Speed=3000;% choose speed (pulses/sec) of conveyor belt stepper motor, -ve values is right and +ve values is left, min speed is -4000 pulses/sec and max speed is 4000 pulses/sec
linear_rail_msg_.Distance=100;% distance of travel in mm
linear_rail_svc_.call(linear_rail_msg_);% send message

```




If you require further functionality, please contact Gavin.
