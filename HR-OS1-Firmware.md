###Firmware Source & Download

Currently we are using a modified CM-730 firmware developed by Farrell Robotics and adapted for use with the Arbotix-Pro by Interbotix Labs.  

The Github repo for the  Arbotix-Pro firmware is found here: 

https://github.com/Interbotix/ArbotixPro.git

###Programming the Arbotix-Pro

The Arbotix-Pro does not use the ROBOTIS CM-730 bootloader, which is proprietary and closed source. THe board's firmware is directly programmed via a compatible JTAG programmer, such as the the [ST-LINK/V2 in-circuit debugger/programmer for STM8 and STM32](http://www.st.com/web/catalog/tools/FM146/CL1984/SC724/SS1677/PF251168#)

The Arbotix-Pro has a 10-pin Cortex Debug connector. We are currently using a custom JTAG programming jig that will be available to beta users in late May 2015, however a standard 0.05" 10pin connection can be used if held in place.





###Additional Reference & Documentation

* [Cortex Debug Connector Spec](http://infocenter.arm.com/help/topic/com.arm.doc.faqs/attached/13634/cortex_debug_connectors.pdf)
* [ST-Link/V2 JTAG Debug/Programmer](http://www.st.com/web/catalog/tools/FM146/CL1984/SC724/SS1677/PF251168#)
* [GCC ARM Toolchain Linux](https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded)
* [ST Link Tutorial](http://hertaville.com/2013/09/02/stm32f0discovery-part-1-linux)

