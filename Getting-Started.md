## 1. Gladius

Download and install, or update to the latest version of our Control Software, Gladius


https://github.com/Zealandia-Systems/Gladius/releases


## 2. Connect to the machine

1) Open Gladius, 
2) Click the Big Blue button "Disconnected" to show the drop down menu. 
3) Select the correct com port, and hit "Open".


## 3. Home your machine

Press "Homing" to home your machine.  It will move and home all the axis'.


## 4. Moving the Machine


On the right hand side of the screen, you will see some arrows and stuff.  Clicking the arrows will cause the machine to move.  At the top of that segment is a little keyboard, and hovering your mouse over it will tell you its keyboard shortcuts. 

You can change the distance in which the machine moves by clicking the big + or - buttons, or by dropping down the box above them.

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/AxisActive.png)


## 5.   Have fun!

Now the machine is enabled and ready to be used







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



### WCS Touch Plate


In order to set your first Work Place Coordinates (WCS in future reference) we have to use the Touch Plate.  This will only work if you have already done a manual Tool Change function to set the first tool length with your Tool Probe.  Plug the touch plate into the front of the machine.


Place the plate on the work piece and jog the spindle so that the tool is in the middle and about 15mm above the bottom of the pocket on the plate. 


Inside Gladius, make sure you have the correct corner that you are probing, set in the probe screen.  Make sure the correct tool diameter is set as well... otherwise this will cause you some grief 😊


Hit XYZ Probe to automatically start the probe function.


Here's a little video  https://youtu.be/dJzfIMFA8z4


