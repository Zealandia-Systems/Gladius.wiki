## Workspace

The workspace in Gladius is very similar to CNCjs.

There are widgets located around the main screen.

### Connection

You must click the "Disconnected" button to ensure the menu drops down.  Here you can select various com ports and options before connecting to your machine

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/ConnectionDialog.png)

### Console

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/ConsoleConnected.png)

### G-Code Viewer 

### Visualizer

### Laser Widget

### Probe Widget

This widget helps you use a touch plate to set your Work Coordinate System offsets.   In order to use the "Probe XYZ" Function, you must have selected the correct corner you have placed the touch plate onto.

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/ProbeNotActive.png)

### Spindle Widget

This Widget provides manual Spindle Control

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/SpindleActive.png)

### Controller Status

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/ControllerActive.png)


## Settings

Clicking on Settings will open up a tabbed UI.

###  General

###  Tools

###  Work Coordinates

![](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/CoordinateSystemsActive.png)

###  Pockets

###  Connection Error

If you are not connected to the machine, you will not be able to edit any machine based settings.  Please ensure that you are connected to the machine and that the machine is responding to your commands - if there is a bug and the firmware has hung, please lodge a support ticket with us.  Reset the controller by down powering and re-powering ensuring that the USB is also disconnected.

![Settings Tab Connection Error](https://github.com/Zealandia-Systems/Gladius/blob/master/Wiki/Images/SettingsTabConnectionError.png)



## Keyboard Shortcuts

These are the current keys used in the cnc (from v0.15.3).

* ! - Feed Hold
* ~ - Resume
* ctrl + alt + command + h - Homing
* ctrl + alt + command + u - Unlock
* ctrl + alt + command + r - Reset
* ctrl + alt + command + x - Select/Deselect X Axis
* ctrl + alt + command + y - Select/Deselect Y Axis
* ctrl + alt + command + z - Select/Deselect Z Axis
* ctrl + alt + command + a - Select/Deselect A Axis
* ctrl + alt + command + b - Select/Deselect B Axis (Supported in v1.9.15)
* ctrl + alt + command + c - Select/Deselect C Axis (Supported in v1.9.15)
* ctrl + alt + command + = - Toggle Jog Distance
* ctrl + alt + command + + - Increase Jog Distance (Supported in v1.9.15)
* ctrl + alt + command + - - Decrease Jog Distance (Supported in v1.9.15)
* ctrl + alt + command + [ - Jog Backward
* ctrl + alt + command + ] - Jog Forward
* ctrl + alt + shift + 7 - Shuttle Backward (Fastest)
* ctrl + alt + shift + 6 - Shuttle Backward (Faster)
* ctrl + alt + shift + 5 - Shuttle Backward (Fast)
* ctrl + alt + shift + 4 - Shuttle Backward (Normal)
* ctrl + alt + shift + 3 - Shuttle Backward (Slow)
* ctrl + alt + shift + 2 - Shuttle Backward (Slower)
* ctrl + alt + shift + 1 - Shuttle Backward (Slowest)
* ctrl + alt + command + 0 - Shuttle Stop
* ctrl + alt + command + 1 - Shuttle Forward (Slowest)
* ctrl + alt + command + 2 - Shuttle Forward (Slower)
* ctrl + alt + command + 3 - Shuttle Forward (Slow)
* ctrl + alt + command + 4 - Shuttle Forward (Normal)
* ctrl + alt + command + 5 - Shuttle Forward (Fast)
* ctrl + alt + command + 6 - Shuttle Forward (Faster)
* ctrl + alt + command + 7 - Shuttle Forward (Fastest)

## Tool Change

This function automatically calls an M6 command, sending the spindle to the front left of the machine, by the emergency stop, ready to accept a new tool.  It will then ask for confirmation of the tool being installed, and upon accepting it will probe the Z height automatically using the Z offset probe.

## Work Coordinate Systems



## Work Coordinate Probing Functions