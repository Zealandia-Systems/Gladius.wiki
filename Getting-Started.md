## 1. Gladius

Download and install, or update to the latest version of our Control Software, Gladius


https://github.com/Zealandia-Systems/Gladius/releases


## 2. Connect to the machine

1) Open Gladius, 
2) Click the Big Blue button "Disconnected" to show the drop down menu. 
3) Select the correct com port, and hit "Open".

## 3. Home your machine

Press "Homing" to home your machine.  It will move and home all the axis'.

## 4.   Have fun!

---
## Firmware


Download the latest firmware for your machine here:

[Fix broken link]

 

In order to do a firmware update, you will need to enter M997 into the console in Gladius.   Once you do this, the controller will restart and open a USB drive on your PC.  Click and drag or copy and past this attached firmware file into the USB drive.  Once complete, the controller will automatically reboot and install the update.

## SwordFish Post Processor

###  Autodesk Fusion 360

https://github.com/Zealandia-Systems/fusion360-postprocessor/releases

(You may have to, right click -> Save As -> All File Types -> Swordfish.cps)

Handy guide to installing a Post Processor in Fusion360

https://www.youtube.com/watch?v=eY8e4un-wm0

### Vectric V-Carve

https://github.com/Zealandia-Systems/Swordfish-Vectric-Postprocessor

Handy guide to installing a Post Processor in Vectric software

https://www.youtube.com/watch?v=beq82_AOIFE

---
## Moving the Machine


On the right hand side of the screen, you will see some arrows and stuff.  Clicking the arrows will cause the machine to move.  At the top of that segment is a little keyboard, and hovering your mouse over it will tell you its keyboard shortcuts. 

You can change the distance in which the machine moves by clicking the big + or - buttons, or by dropping down the box above them.

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/AxisActive.png)

---

## Tool Offset Probe Calibration


Now as it is a brand new machine, you will need to calibrate the tool probe. 

Before calibrating the G59.9 (tool probe) WCS, you should install a tool into the spindle, sticking out roughly 35mm.

Move the spindle directly above the tool probe, before running the following g-code.

 

    ; clear any active tool offset
    G49
    ; select the tool probe wcs
    G59.9
    ; run the probe
    G37
    ; set the coordinates
    G10 L20 P60 X0 Y0
    ; save the settings
    M500
    ; Return to G54 Coordinate system
    G54

Here is a little video on how it functions once its calibrated.  Get a 6mm drill bit or one of your new tools, measure it with some calipers as you will need it for the calibration.
https://youtu.be/LnDZ8_u_FLo


---
## WCS Touch Plate


In order to set your first Work Place Coordinates (WCS in future reference) we have to use the Touch Plate.  This will only work if you have already done a manual Tool Change function to set the first tool length with your Tool Probe.  Plug the touch plate into the front of the machine.


Place the plate on the work piece and jog the spindle so that the tool is in the middle and about 15mm above the bottom of the pocket on the plate. 


Inside Gladius, make sure you have the correct corner that you are probing, set in the probe screen.  Make sure the correct tool diameter is set as well... otherwise this will cause you some grief 😊


Hit XYZ Probe to automatically start the probe function.


Here's a little video  https://youtu.be/dJzfIMFA8z4

 


---
## Setting Workspace Limits

You will need to make sure limits are set:

 
    ### P2 Workspace

    M212 X0 Y0 Z-150

    M213 X1330 Y930 Z0

    ### P3 Workspace

    M212 X0 Y0 Z-150

    M213 X1330 Y1330 Z0

    ### P4 Workspace

    M212 X0 Y0 Z-150

    M213 X1330 Y2630 Z0

---
## Enabling Automatic Tool changer function

     M2000 O2 ?/tooling >{"automatic":true}


---
## Selecting installed VFD

You will need to set the default spindle driver:

 

    1.5kw:

    M2000 O0 ?/tooling/drivers/0 >{"index":0,"type":0}

    M2000 O0 ?/tooling/driverParameters/0 >{"index":0,"driver":0,"id":10,"value":18000}
 

    2.2kw:

    M2000 O0 ?/tooling/drivers/0 >{"index":0,"type":0}

    M2000 O0 ?/tooling/driverParameters/0 >{"index":0,"driver":0,"id":10,"value":18000}

 
    6kw:

    [fix]
 

 

---
## Running your Machine

### Startup procedure:

    Turn on your Machine at the controller
    Make sure the USB is connected to the Computer
    Connect to your machine through Gladius
    Home the machine
    Run a tool change to set machine work co-ordinates
    Run the XYZ Probe, or manually set work coordinates
    Press X0Y0 and Z0 to move the machine to work coordinate origin to verify position.
    Ready to go! Run your GCode

 

### Spindle Warmup:

The warmup should be performed before use to increase the longevity of your machine.  Each stage should be held for 120 seconds (two minutes)

    7,500 RPM
    9,000 RPM
    11,500 RPM
    15,000 RPM
    18,000 RPM
