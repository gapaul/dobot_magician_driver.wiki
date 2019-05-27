To interface matlab code with the dobot_magician_driver, your matlab requires configuration. A matlab gen file is needed for sending and receiving supported message types. 
For more information go to https://au.mathworks.com/help/robotics/ug/ros-custom-message-support.html
  
# Optional (Creating matlab gen file)
skip this step if you are using a downloaded matlab gen file
1. go to a preferred directory (eg: desktop)
2. create a folder named dobot_magician
3. download or clone the repository into the dobot_magician folder
4. unzip dobot_magician_driver-master.zip
5. rename unzipped folder (dobot_magician_driver-master) to dobot_magician_driver
6. install Robotics System Toolbox Interface for ROS Custom Messages
in matlab's command window type  
```
roboticsAddons 
```

7. in matlab's command window type folderpath = 'path of dobot_magician folder';    
Example:
```
folderpath = 'c:\Users\student\Desktop\dobot_magician';
```
8. generate custom msg
```
rosgenmsg(folderpath)
```
9. The generated file should appear in dobot_magician folder as matlab_gen. Rename folder to matlab_gen_dobot_driver

# Configuring MATLAB

If you downloaded matlab gen file unzip *matlab_gen_dobot_driver.zip* and place in preferred destination

## WINDOWS

***1.Open  and edit javaclasspath.txt***

### option1
if you install MATLAB in the default folder the javaclasspath.txt should be located in: C:\\Users\\%USERNAME%\\AppData\\Roaming\\MathWorks\\MATLAB\\R2018a

### option2
This can also be done in MATLAB command window
```
cd(prefdir)

edit javaclasspath.txt
```

NOTE: If this file does not exist you will need to create it.

***2.Add the file locations of the .jar file as a new line and save the file:***

Example:

C:\\Users\\%USERNAME%\\Downloads\\Robotics2018\\matlab_gen_dobot\\jar\\dobot_magician-0.0.0.jar


***3.Add the custom message folder to the MATLAB path by executing:***
in MATLAB command window
```

addpath('Location of msggen folder’)
```
Example:
```
addpath('C:\\Users\\%USERNAME%\\Downloads\\Robotics2018\\matlab_gen\\msggen')
```
savepath

3.Restart MATLAB and verify that you can use the custom messages. Type ”rosmsg list” and ensure that the output contains the generated custom message types.

4.Type 'javaclasspath' in matlab. Check that the .jar file has been added to the STATIC JAVA PATH

## LINUX

***1.Edit or create javaclasspath.txt***

(a) Open a new terminal

(b) Enter:
```
cd ~/.matlab/R2018a
```
where R2018a is the version of your matlab
(c) Using a text editor add the location of the .jar file

Example:

Enter:
```
gedit javaclasspath.txt
```
Type:

/home/student/Robotics2018/matlab_gen/jar/dobot_magician_driver-0.0.0.jar

If you are using your own device the version and location of the MATLAB install
may be different

Save and close file

***2.Add the custom message folder to the MATLAB path (requires sudo)***

Example:  
(a) Open a new terminal

(b) Enter:

cd /usr/local/MATLAB/R2018a/toolbox/local

On your own PC the location of the pathdef.m may be different also "toolbox" may
be "Toolbox". You can search for files in linux with: '''sudo updatedb''' then
'''locate filename.m'''. See
more [here](http://linux-sxs.org/utilities/updatedb.html)

(c) Enter:
```
sudo gedit pathdef.m
```
(d) Enter:

'/home/student/Robotics2018/matlab_gen/msggen:', ...

3.Restart MATLAB and verify that you can use the custom messages. Type "rosmsg
list" and ensure that the output contains the generated custom message types.

4.Check for .jar file

Type 'javaclasspath' in matlab. Check that the .jar file has been added to the
STATIC JAVA PATH