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
This shows the current stage position (PI and Thorlabs).
### Axis Control Boxes
These 3 boxes are where coordinates for moves are input. The units are **always** millimeters. The submit button is used to submit the movement to the stage, whereon the stage will move to either the relative or absolute coordinates in the box, depending on the configuration selected by the selector.
### Axis Enable Buttons

