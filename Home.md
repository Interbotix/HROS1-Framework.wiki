

Welcome to the HROS1-Framework wiki! This Wiki is intended to give additional information about using this software framework with the [HR-OS1 Humanoid Research Robot](http://www.trossenrobotics.com/HR-OS1).

![](http://i.imgur.com/kDP9SQr.jpg?1)

HROS1-Framework, based on Darwin-OP framework, is a collaborative software project based on the open source Darwin-OP Framework, with the intent to continue development, implement an API to expose higher level functions of the framework, and develop additional features.

To setup your HR-OS1 kit, check out each link in the following list. Make sure to follow the links sequentially, as each step relies on previous steps.

<ol>
	<li><a href="http://learn.trossenrobotics.com/index.php/getting-started-with-the-arbotix/11-lipo-battery-guide">Battery Care Instructions</a>
	<li>[[Hardware Overview]]
	<li>Main Processor Choice - [[Raspberry Pi Vs Intel Edison]]
	<li>Electronics & Framework Setup
		<ul>
			<li>[[HR OS1 Electronics and Framework Setup (Raspberry Pi)]]
			<li>[[HR OS1 Electronics and Framework Setup (Intel Edison)]]
		</ul>
	<li>Set DYNAMIXEL servo IDs
		<ul>
			<li>[[Setting DYNAMIXEL Servo ID with the DXL_Monitor]] - Recommended Command Line Interface
			<li><a href="https://www.youtube.com/watch?v=SCO_8nrldDE">Setting DYNAMIXEL Servo ID with RoboPlus / DYNAMIXEL Wizard</a> - Optional GUI interface (Windows Only )
</ul>
<li>Misc.
<ul>
	<li><a href="https://github.com/Interbotix/HROS1-Framework/wiki/ps3_demo#pairing-the-sixaxis-controller-to-your-robot">Pair PS3 Controller to Intel Edison or RPi2</a>
	<li><a href="http://learn.trossenrobotics.com/projects/155-hr-os1-kit-assembly-guide.html">Robot Assembly Guide </a>
	<li>[[rme]] Robot Motion Editor for robot animation and playback.
	<li>[[ps3_demo]] PS3 Sixaxis controller demo, WIP/unstable
	<li>[[node_server]] Node.js API Server, WIP
</ul>
</ol>

References and recommended reading:
* [Original Darwin-OP Framework source code](https://sourceforge.net/projects/darwinop/)
* [Darwin-OP Development Documentation](http://support.robotis.com/en/techsupport_eng.htm#product/darwin-op/development.htm)
* [Darwin-OP Framework Documentation](http://support.robotis.com/en/techsupport_eng.htm#product/darwin-op/development/framework.htm)