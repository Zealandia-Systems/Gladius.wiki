## Current GCode Commands Supported by SwordFish


## G Commands

### G0

Rapid move, Linear

### G1  

Feed Move, linear

### G2

Arc or Circle, CW

### G3

Arc or Circle  CCW

### G20

Inch Units

### G21

MM Units

### G37

Single Z-Probe.  Tool must be positioned above the probe, which is set by WCS G59.9 X0 Y0 position

### G54 - G59.9

Workspace Coordinates

### G90

Absolute Positioning

### G91

Relative Positioning


## M Commands

### M0-M1

Unconditional Stop

### M3

Spindle on, Clockwise

### M4

Spindle on, counter-clockwise

### M5

Spindle stop

### M7

Coolant - Mist

### M9

Coolant Off

### M12

Coolant - Air

### M20

List SD Card

### M21

Initialise SD Card

### M22

Release SD Card

### M23

Select SD File

### M24

Start or resume SD Program

### M25

Pause SD Program

### M26

Set SD position

### M27

Report SD program status

### M28

Start SD Write

### M29

Stop SD Write

### M30

Delete SD File

### M31

Program Time

### M32

Select and Start

### M33

Get long path

### M34

SDCard Sorting

### M119

Retrieve Endstop Status 

### M997

Restart into firmware update mode.  This will open a USB Drive and wait for you to copy-paste the new firmware file into the Drive.