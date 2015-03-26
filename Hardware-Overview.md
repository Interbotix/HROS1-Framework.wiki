### Robot Hardware Architecture
* [Main CPU](https://github.com/Interbotix/HROS5-Framework/wiki/Hardware-Overview#intel-nuc-sbc) - This is the [Intel NUC D54250WYB SBC](http://www.intel.com/content/www/us/en/nuc/nuc-board-d54250wyb.html), and is robot's main CPU which runs an Ubuntu 14.04 LTS Operating System. The HR-OS5 Framework is installed to the OS to communicate to the Subcontroller.
* [Subcontroller](https://github.com/Interbotix/HROS5-Framework/wiki/Hardware-Overview#subcontroller) - This is the Arbotix-Pro/CM-730 ARM subcontroller. The Subcontroller acts as the main interface of the Main CPU to the robot's servos, sensors, and communications. 
* [Dynamixels](https://github.com/Interbotix/HROS5-Framework/wiki/Hardware-Overview#dynamixel-robot-servos) - These are the actuators which comprise the majority of the robot's internal structure and joints. They communicate on a 1-3mbps half-duplex TTL serial bus, connected to the Main CPU through the Subcontroller.

### Power Connections
* The main power switch is located between the legs, on the underside of the torso. Flip the switch towards the front of the robot to enable main power, flip the switch towards the rear of the robot to disable main power. Do not attempt to disable power while robot is actively walking, rather pull the power plug from the back of the robot in case of emergency or uprising. 
* This main power switch harness handles switching the main power on/off. The output goes to the robot's Subcontroller, which in turn supplies power to the Intel NUC SBC. The input of this connection is the Black/Red power cable terminated in a Male Deans T-Connector plug coming out of the back of the robot's torso. 
* Tethered power can be supplied to the robot via the included 12v 10amp power supply + Barrel Jack to Female Deans T-Connector adapter. Powering the robot via 12v 10amp Power Supply should be reserved for basic testing, programming, and motion page creation only. While the robot can technically walk using this power supply, the servos are too powerful to operate at full torque while on tethered power and can cause instability. To test walking gaits and remote control demos, please power the robot using the integrated LiPo batteries.

### LiPo battery power
* [LiPo Battery Guide](http://learn.trossenrobotics.com/index.php/getting-started-with-the-arbotix/11-lipo-battery-guide)
* Battery power can be supplied to the robot for untethered use via the integrated pair of 2S 7.4v 4000mAh LiPo batteries. These two batteries are connected in series using the supplied Y-Splitter Series LiPo Cable. The Y-Splitter has two Male T-Connector plugs and one Female T-Connector plug. The Male plugs are connected to each respective battery pack, and the Female plug is connected to the main power input. (Picture)
* Always use a LiPo Battery Monitor when operating the robot on untethered battery power. If the batteries are drained too low, the robot will become unstable and the batteries can be damaged. 
* Please use caution charging or using LiPo Batteries. These batteries can cause fires if improperly used, charged, or discharged. We recommend removing the batteries prior to charging the robot, and to never leave the batteries unattended while charging.
* If the LiPo Battery Monitor signals alarm indicating low voltage: immediately cease operation of the robot, move into a sitting position, and initiate a complete shut down before turning off main power switch. 

### Intel NUC SBC
* The Intel NUC power button is located on the front-right corner of the board. By default, this must be pressed briefly to initiate a boot-up of the NUC. It can be reached through the right-side venting holes of the torso shelling using the included hex driver. 
* The robot can be configured to automatically power on the NUC when the main power is applied by going into the BIOS (F2 key at POST) of the NUC and configuring:
 `Advanced Options > Power > After Power Failure: Power On`
* [Intel NUC BIOS Glossary.](http://download.intel.com/support/motherboards/desktop/sb/biosglossary_nuc_v02.pdf)

### Subcontroller
* The Subcontroller handles power management & Communication with the Dynamixels, I/O breakouts, serial communications, and contains the robot's IMU (Intertial Measurement Unit) for balance. 
* Commands are sent to it using the Dynamixel protocol, interfacing to the main computer via a serial USB connection `/dev/ttyUSB0`
* The Subcontroller interfaces with the HR-OS5 Framework using the [CM730 Library](https://github.com/Interbotix/HROS5-Framework/blob/master/Framework/src/CM730.cpp) within the Framework folder, and the [LinuxCM730](https://github.com/Interbotix/HROS5-Framework/blob/master/Linux/build/LinuxCM730.cpp) Library to handle OS-specific functions.
* Beta HR-OS5 units shipped with the Robotis CM-730 subcontroller, which is being replaced by the Arbotix-Pro. Software and general usage should be very similar between the two, more details will be available upon release of Arbotix-Pro.

Additional Info:
* [CM730 & PlatformCM730 Darwin-OP Code Reference](
http://support.robotis.com/en/techsupport_eng.htm#product/darwin-op/development/framework/reference/cm730.htm)
* [LinuxCM730 Code Reference](http://support.robotis.com/en/techsupport_eng.htm#product/darwin-op/development/framework/platform_porting/linux/linuxcm730.htm)
* [CM-730 Hardware Specifications & Register Table](http://support.robotis.com/en/product/darwin-op/references/reference/hardware_specifications/electronics/sub_controller_(cm-730).htm)


### Dynamixel Robot Servos

Robotis Dynamixels are the top-tier actuator choice in the industry for researchers and universities Dynamixel actuators have been used by every major university, research lab, military & government research lab, and robotic competition worldwide. Each Smart Actuator has an onboard microprocessor to facilitate bus communication, positional feedback, temperature & load monitoring. The casing of each servo is built specifically with robotics in mind, providing easy to use mounting rails and a comprehensive bracket system available for building robotic limbs. TTL and RS-485 serial communication allows for daisy-chainable bus connections at up to 1-3mbps. In addition, the Dynamixel’s onboard MCU has a set of user customizable features, allowing users to tune the servos in specifically for their application.

* Dedicated onboard MCU
* Adjustable torque, speed, and response
* Position, load, voltage, temperature feedback
* Daisy-chainable Serial Communication
* Wide range of sizes, strengths, and communication options
* Modular mounting design with comprehensive brackets and
frames
* 3D models, dimensional drawings, full documentation available

The HR-OS5 Humanoid Research Robot uses the following Dynamixel Servos:
* 12x [MX-106T Dynamixel Actuator](http://www.trossenrobotics.com/p/mx-106t-dynamixel-robot-servo.aspx)
* 6x [MX-64T Dynamixel Actuator](http://www.trossenrobotics.com/p/mx-64t-dynamixel-robot-servo.aspx)
* 2x [MX-28T Dynamixel Actuator](http://www.trossenrobotics.com/p/mx-28t-dynamixel-robot-servo.aspx)

More information on Dynamixel communication protocols and specifications can be found on the links above, or directly from the [Robotis e-Manual website](http://support.robotis.com/en/techsupport_eng.htm#product/dxl_main.htm).

* [DXL 1.0 Communication Protocol](http://support.robotis.com/en/techsupport_eng.htm#product/dynamixel/dxl_communication.htm)

### HR-OS5 Dynamixel ID Assignments

* ID_R_SHOULDER_PITCH     = 1
* ID_L_SHOULDER_PITCH     = 2
* ID_R_SHOULDER_ROLL      = 3
* ID_L_SHOULDER_ROLL      = 4
* ID_R_ELBOW              = 5
* ID_L_ELBOW              = 6
* ID_R_HIP_YAW            = 7
* ID_L_HIP_YAW            = 8
* ID_R_HIP_ROLL           = 9
* ID_L_HIP_ROLL           = 10
* ID_R_HIP_PITCH          = 11
* ID_L_HIP_PITCH          = 12
* ID_R_KNEE               = 13
* ID_L_KNEE               = 14
* ID_R_ANKLE_PITCH        = 15
* ID_L_ANKLE_PITCH        = 16
* ID_R_ANKLE_ROLL         = 17
* ID_L_ANKLE_ROLL         = 18
* ID_HEAD_PAN             = 19
* ID_HEAD_TILT            = 20
