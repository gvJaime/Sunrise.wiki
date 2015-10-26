#Optoma ML750 Hacking Instructions

##Introduction
When first imagining the concept of the Sunrise printer, it came into attention that every maker-style DLP 3D printer out there has a very big projector, this is a result of choosing a 1080p resolution setting. This machine has compacity in mind... sort of. So projector size has been the main concern here. The ML750 just happens to offer 700 lumen in a 100x105x40 package, which for small home facilities is enough to give results.

##The hack

The Optoma, although small, has a long throw distance. This makes it impossible to properly focus an image at the distance required.
In order to make it happen, the optics need to be displaced forward a little distance, so the focus happen nearer. This will be achieved by using M2 nuts as a spacer.

##What we need

* An Optoma ML750 projector
* A small phillips screw driver.
	* The tip must be around 2,4mm wide and 20mm long, or you may run into problems because of the screw driver not reaching certain screws
	* If it's slightly magnetized, it will be better. This screw driver must be able to place screws through very narrow places.
* A small flat screw driver, to lift flaps with care.
* Small pliers.


##Step by step guide

**PLEASE NOTE:** This procedure is in no way approved by Optoma. The projector warranty will be void by the very first step, so make this modifications under your own responsibility. Making this procedure without proper care can render the projector unusable.

Work in a clean environment, free of dust. And if possible, use anti-static protections, because the electronic board will be reached and dissasembled in this process. Have small recipients to temporarily store every bolt or piece, for later reassembly.

###Step 1: Upper case removal

<img src="./Photos/Hacktoma/IMG_5731.JPG" height="285" align="center">

Turn the Optoma upside down, you can see there is 4 screws.

<img src="./Photos/Hacktoma/IMG_5733.JPG" height="285" align="center">

One of them is covered by this "Void if Torn" sticker. You can try to unstick it carefully if you want...

<img src="./Photos/Hacktoma/IMG_5734.JPG" height="285" align="center">

...but that's not how I roll.

<img src="./Photos/Hacktoma/IMG_5735.JPG" height="285" align="center">

Progress unscrewing the bolts until you have them 4. There is a chance that one of them will be stuck inside the lower case, if this happens, turn the screw driver until you feel the thread is slipping, and when you remove it, pay attention if it happens to fall by it's own.

<img src="./Photos/Hacktoma/IMG_5737.JPG" height="285" align="center">

Although the upper case feels it's loose, we are not finished yet. There is a fifth screw we must remove before it can come off.

<img src="./Photos/Hacktoma/IMG_5738.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5740.JPG" height="285" align="center">

After releasing the the case with the help of a flat screw, lift and lean the case towards the back part (carefully because it is still attached to the rest of the electronics by that bronze ribbon). Take the upper case out of the way like if you were opening a box, and open it enough for you to be able to make your way to the ribbon. 

The ribbon detaches from the keypad electronics on the upper case by pulling the white part of the connector. The white part makes a subtle *click* when released, please note that you will have to pull both of the sides of the part. 

After that, the ribbon comes out freely.

Set the upper case aside in a place where it can be safe, and we go on to the next step.

####Step 2: Back case removal

<img src="./Photos/Hacktoma/IMG_5750.JPG" height="285" align="center">

Through the gap bewteen the ribbon and the speaker, you can see a tiny little screw sitting down there. Unscrewing it releases the back case.

<img src="./Photos/Hacktoma/IMG_5751.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5759.JPG" height="285" align="center">

With the help of the flat screwdriver, take the back case out. Don't set it aside yet because it's still held by the speaker's cable. Using the pliers, gently pull the plug. Then you can take the back case to a safe place and go on with the disassembly.

####Lower case removal

<img src="./Photos/Hacktoma/IMG_5743.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5744.JPG" height="285" align="center">

First, we need to remove the front lens top. It goes out with a simple twist, but you need to make a little force until it gets loose. 

<img src="./Photos/Hacktoma/IMG_5745.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5746.JPG" height="285" align="center">

After that, simply pull from it. You can keep that away, because reassembly of this part is not possible once the hack has been made.

<img src="./Photos/Hacktoma/IMG_5752.JPG" height="285" align="center">

Now, remove the kapton tape pieces that hold the LED cables in place. Disconnect them if you want because you will need to take them out of the way to unscrew the next 3 bolts:

* <img src="./Photos/Hacktoma/IMG_5755.JPG" height="285" align="center"> One between the red and green cables, and the iron core

* <img src="./Photos/Hacktoma/IMG_5756.JPG" height="285" align="center"> Other between the iron core, and the front led

* <img src="./Photos/Hacktoma/IMG_5757.JPG" height="285" align="center"> And the last one, between the side fan, and the foam barrier.

These three bolts will take skill to remove, and to reinstall. For this kind of steps you will want to have a magnetized screwdriver.

<img src="./Photos/Hacktoma/IMG_5761.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5762.JPG" height="285" align="center">

Carefully pull from the electronics board, trying not to hold it from the optics, nor the fans. Be careful not to break the thermal film that sticks the processor to the lower case.

<img src="./Photos/Hacktoma/IMG_5763.JPG" height="285" align="center">

Now you have the electronics free to keep on with the disassembly.

####Motherboard removal

<img src="./Photos/Hacktoma/IMG_5768.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5769.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5770.JPG" height="285" align="center">

To remove the motherboard from the projection unit, you need to unscrew three screws. The one in the first blurred photo is next to the 'U' shaped indentation on the top.

<img src="./Photos/Hacktoma/IMG_5765.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5767.JPG" height="285" align="center">

If you look behind the side fan, (which is stuck in place by some 2-face adhesive tape) you can see there is a connector. This connector is the reason we can't reach the optics' screws.

<img src="./Photos/Hacktoma/IMG_5771.JPG" height="285" align="center">

Gently pull from the electronics, making sure that the connector detaches normally. Disconnect the blue, red, and green LED cables if you haven't already.

<img src="./Photos/Hacktoma/IMG_5772.JPG" height="285" align="center"><img src="./Photos/Hacktoma/IMG_5773.JPG" height="285" align="center">

The motherboard can be put in a safe place, and we have the projection unit ready to make the modification.

