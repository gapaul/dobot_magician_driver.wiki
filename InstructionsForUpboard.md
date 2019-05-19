#**Instructions for Upboard and Dobot robot**#

##On windows only (required to ssh in upboard)##

Download PuTTY at <https://www.putty.org/> and install

![](media/cd4462ccccfe0f4b4aefd609e83ad253.png)

![](media/cc5851ad1edb957690dfa9b90fbc8923.png)

##Connecting windows pc to upboard##

1.Load putty

2.Select SSH and type 192.168.0.50 Ensure the port number is set to 22

3.Login as student

4.Password student

![](media/165781d1615e25602b04e0cbe6b26415.png)

5.In ssh terminal type
```
#!Text
roslaunch dobot_magician dobot_magician.launch
```

##Connecting linux or mac to upboard##

1.Load terminal

2.type
```
#!Text
ssh student\@192.168.0.50
```
3.type student as password

4.In ssh terminal type
```
#!Text
roslaunch dobot_magician dobot_magician.launch
```