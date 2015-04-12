The HR-OS1 Framework comes with a program 'DXL_Monitor' or DYNAMIXEL Monitor. This program is very useful for writing/reading data from the DYNAMIXEL servos and the ArbotiX Pro. In this article we'll show you how to use the DYNAMIXEL Monitor to set the servo IDs on your AX-12A servos.

<a href="http://www.youtube.com/watch?feature=player_embedded&v= lf1aIORNOAw
" target="_blank"><img src="http://img.youtube.com/vi/lf1aIORNOAw/0.jpg" 
alt="ID Servos HR-OS1" width="240" height="180" border="10" /></a>


Before you can use the DYNAMIXEL Monitor you'll need to have your electronics setup and have the HR-OS1 Framework downloaded and compiled. 

By default, all of the AX-12A servos come factory set to ID #1. For the robot to function correctly, each servo needs to be set to a unique ID. Using the DYNAMIXEL monitor you can change the ID of each servo to a new desired ID. If you have multiple servos with the same ID # on the DYNAMIXEL chain, you will see erratic behavior. Because of this, you should only have one servo plugged in at a time while setting the IDs of your servo.