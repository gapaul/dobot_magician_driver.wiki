#**Configuring MATLAB**#

In the repository unzip *matlab_gen_dobot* and place in preferred destination

##WINDOWS##

***1.Open  and edit javaclasspath.txt***

option1
if you install MATLAB in the default folder the javaclasspath.txtbshould be located in: C:\\Users\\%USERNAME%\\AppData\\Roaming\\MathWorks\\MATLAB\\R2018a

option2
This can also be done in MATLAB command window
```
#!Text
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
#!Text
addpath('Location of msggen folder’)
```
Example:
```
#!Text
addpath('C:\\Users\\%USERNAME%\\Downloads\\Robotics2018\\matlab_gen\\msggen')
```
savepath

3.Restart MATLAB and verify that you can use the custom messages. Type ”rosmsg list” and ensure that the output contains the generated custom message types.

4.Type 'javaclasspath' in matlab. Check that the .jar file has been added to the STATIC JAVA PATH

##LINUX##

***1.Edit or create javaclasspath.txt***

(a) Open a new terminal

(b) Enter:
```
#!Text
cd ~/.matlab/R2018a
```
where R2018a is the version of your matlab
(c) Using a text editor add the location of the .jar file

Example:

Enter:
```
#!Text
gedit javaclasspath.txt
```
Type:

/home/student/Robotics2018/matlab_gen/jar/robotics_cyton-0.0.0.jar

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
#!Text
sudo gedit pathdef.m
```
(d) Enter:

'/home/student/Robotics2018/matlab_gen/msggen:', ...

3.Restart MATLAB and verify that you can use the custom messages. Type "rosmsg
list" and ensure that the output contains the generated custom message types.

4.Check for .jar file

Type 'javaclasspath' in matlab. Check that the .jar file has been added to the
STATIC JAVA PATH