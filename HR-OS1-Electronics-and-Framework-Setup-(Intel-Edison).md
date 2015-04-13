This article will show you how to set up setup the electronics for your HR-OS1 using the Intel Edison as the main CPU. You will need the following items.

<ul>
	<li>1 x Intel Edison
	<li>1 x Intel Edison Mini Breakout Board
	<li>1 x 12v 10A Switched Mode Power Supply (SMPS)
	<li>2 x Power Jumpers (1 red, 1 black)
	<li>1 x 4-pin cable
	<li>1 x USB to 4-pin adapter board
	<li>1 x USB on-the-go cable
</ul>


##Mount the Intel Edison 
Look at the underside of the Intel Edison board and locate the 70-pin connector. You will need to match this connector up with the 70-pin connector on the mini breakout board. Once you have the correct orientation you can lower the Edison onto the screw posts on the mini breakout board. Gently push the edison down until the 70-pin connectors snap together.


##Prepare the USB cable

First you will need to prepare the data cable to connect the ArbotiX-Pro to the Intel Edison breakout board. Take the 4-pin cable and plug it into the USB to 4-pin adaptor board. Now plug the adaptor board into the female port on the USB on-the-go cable. when you plug the two together, the gold metal pads on the adaptor board  should face up and the USB symbol on the USB on-the-go cable should face up. 


<a href="http://learn.trossenrobotics.com/images/assembly/hros1/001030.jpg"><img src="http://learn.trossenrobotics.com/images/assembly/hros1/001030.jpg" style="width:100%;"></a>

This picture shows zip-ties to secure the cable, but you will not need that at this time.

##Connect Edison/ArbotiX Pro Data

Plug the 4-pin cable into the avaialble 4-pin connector on the ArbotiX pro that sits next to the micro USB cable. Do NOT plug it into either of the two 4-pin connectors that sit next to the 3-pin DYNAMIXEL connectors. Plug the other end of the cable (the USB-micro end) into the USB micro port on the Intel Edison that is next to the power jumpers.


##Connect Edison/ArbotiX Power

The power jumpers on the mini breakout board are the pins closest to the USB ports. The pin closest to the end of edge of the board is the ground pin, and should be plugged into the black jumper wire. The second pin that is further from the edge of the board should be plugged into the red wire.

<a href="http://learn.trossenrobotics.com/images/assembly/hros1/000913.jpg"><img src="http://learn.trossenrobotics.com/images/assembly/hros1/000913.jpg" style="width:100%;"></a>

The power jumpers on the ArbotiX Pro are located next to the power regulators. Plug the black cable into the pin labeled 'GND'. Plug the red cable into the pin labeled 'VIN', the 12v pin.


<a href="http://learn.trossenrobotics.com/images/assembly/hros1/000869.jpg"><img src="http://learn.trossenrobotics.com/images/assembly/hros1/000869.jpg" style="width:100%;"></a>
