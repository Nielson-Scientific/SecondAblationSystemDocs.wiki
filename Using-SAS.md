# Introduction
SAS has many powerful features designed to make nanofabrication and machine calibration as easy as possible. Much of SAS is designed to be operated with a keyboard. For best results, use this software with a keyboard and dedicated mouse.

# Basic Layout
When you first launch SAS, you are greeted by the Control Panel. This is the place for various calibration settings and features. These will be described in more depth below.

<img src="https://github.com/user-attachments/assets/0476c93f-b0a5-455b-ac6b-9112a409e79c" width="600" />

## Stage Control
This is the main place for controlling stage movements manually. The exact layout of this section will depend on the stage configuration, but the main points of interest are described in the below sections.

<img src="https://github.com/user-attachments/assets/ec37677c-37e2-41cd-b7eb-181b2a59331c" width="300" />

### Stage Movement Selector
This is set to relative by default, and determines whether the Stage Control moves are in relative or absolute coordinate space. For example, a relative move of X=5 would move the X direction forward by 5 mm. An absolute move of X=5 would move the stage to X=5mm past the base X starting point.
### Initialize Stage
This runs the initialization process for the stage, resetting any position errors (PI Only).
### Show Pos Button
This shows the current stage position (PI and Thorlabs) and saves the current position to a buffer.
### Axis Control Boxes
These 3 boxes are where coordinates for moves are input. The units are **always** millimeters. The submit button is used to submit the movement to the stage, whereon the stage will move to either the relative or absolute coordinates in the box, depending on the configuration selected by the selector.
### Axis Enable Buttons
Available on PI stage only. Disables or enables the corresponding stepper motor for each axis.
### Submit Row
This contains several buttons used to handle movement commands. 
**Submit**: Submits the current movement. This will read each entry of the axis control boxes and write the values to the stage controller. If a box is left blank, it will be assumed that the axis does not move.
**Stop**: Halts a movement that is in progress
**Return to Saved**: If a position has been displayed on the screen with the Show Pos button, this returns the stage to that position.

## Keyboard Control
This box enables or disables keyboard control. When keyboard control is enabled, you may use various keys on the keyboard to control the stage movements and other aspects of the machine. When enabled, the application window must be in focus (not minimized or in the background) for keyboard shortcuts to work. The keyboard controls are as follows:

*Arrow keys*: Move the stage in the X and Y directions
*Page Up/Down*: Move the stage in the Z direction  
*Asterisk Key*: Set the stage to very slow (very useful for finding the focus in the Z direction)  
*Forward Slash (/)*: Set the stage to very fast speed  
*Plus/Minus Keys*: Increase or decrease the speed of the stage. This is a logarithmic adjustment, so each move will change the speed by about 10%  

## Laser Control
This controls the various laser power settings. The exact nature of this UI will depend on the control system used. In laser control, there are two main entries of note: Power and Voltage. Voltage sets the voltage of the control signal used to regulate laser power. The DAQ creates a control signal between 0V and 5V that informs the laser controller how much power to emit. Most femtosecond lasers follow an exponential power curve; that is to say, 1.0V is not necessarily double the power of 0.5V. Around 1V, a 0.1V increase in the control signal can lead to drastic increases in laser power.