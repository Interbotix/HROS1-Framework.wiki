### walk_tuner Intro

walk_tuner is an application used to tune parameter's of the walking gait used by the robot. The robot's various walking gait parameters can be adjusted while the robot is walking, and the settings can be saved to the config.ini file, found here: [/HROS1-Framework/Data/config.ini](https://github.com/Interbotix/HROS1-Framework/blob/master/Data/config.ini)

Currently, the HR-OS1 config.ini file is tuned for a bare endoskeleton configuration on low pile carpet. This walking configuration is still in development and will receive periodic updates along with other configurations for different floor surface types and robot configurations.

[Robotis Documentation on walk_tuner](http://support.robotis.com/en/product/darwin-op/development/tools/walking_tuner.htm)

### walk_tuner Parameter List

Walking Mode(on/off)
X offset(mm)
Y offset(mm)
Z offset(mm)
Roll(x) offset(degree)
Pitch(y) offset(degree)  
Yaw(z) offset(degree)   
Hip pitch offset(degree)   12.5    
Auto balance(on/off)       ON     
Period time(msec)          581    
DSP ratio                  0.42    
Step forward/back ratio    0.25    
Step forward/back(mm)      0    
Step right/left(mm)        0    
Step direction(degree)     0    
Turning aim(on/off)        OFF    
Foot height(mm)            36    
Swing right/left(mm)       10.6    
Swing top/down(mm)         5    
Pelvis offset(degree)      3.0    
Arm swing gain             1.5    
Balance knee gain          0.04    
Balance ankle pitch gain   0.04    
Balance hip roll gain      0.07    
Balance ankle roll gain    0.07    
P gain                     32    
I gain                     0    
D gain                     0 