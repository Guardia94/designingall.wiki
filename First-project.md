# Welcome to the designingall wiki!
## Audio amplifier.

### Getting started.
Fist of all, before start our project, we have to make a brain storm about what we want. Then, we should looking for the best components that we need in our project.
I give you the bill of material that I made:

ID	/Name	              /Designator	    /Footprint

1. 	TPA3122D2N	/       U1	      /      DIP-20
2. 	33uF	        /       L1,L2	        /    AXIAL-0.4
3.	0.68uF           /      C14,C15	     /       RAD-0.1
4.	1uF	       /        C1,C2	      /      CAP-D3.0XF1.5
5.	Header-Male-2.54_1x2  / LS,RS	    /        HDR-2X1/2.54
6.	0.1uF	         /      C4,C7	 /           RAD-0.1
7.	1uF	        /       C8,C5,C9/	            RAD-0.1
8.	10uF	        /       C3	/            RAD-0.1
9.	0.22uF	       /        C10,C11	/            RAD-0.2
10.	LED-3MM	            /   LED1	 /           LED-3MM/2.54
11.	1kOhm	      /         R1	/            AXIAL-0.3
12.	1000uF	       /        C6,C12,C13	/    CAP-D5.0XF2.0
13.	PVcc+	         /      P5	/            HDR-1X1/2.54
14.	AUDIO IN	 /      P1	/            HDR-3X1/2.54
15.	PGND	      /         P2	/            HDR-1X1/2.54


### After the storm.
Now, we now what we want in our project, so is the moment to study each component (Max/min voltage, Max/min Intensity, heat dissipation, dimensions, etc...).
The most important component in this project is the IC **TPA3122D2N**, because it's which 
makes it possible to amplify the signal input. So this is the buddy we have to study everything.

![](http://www.dzsc.com/icstock/uploadfile/200989111349689.jpg)

### Start with schematic.
In that moment, we now what we need in the project, so it's time to start designing our schematic. We can take a look on the datasheet of our Audio amplifier to now more about the design.
This is how look my schematic:

