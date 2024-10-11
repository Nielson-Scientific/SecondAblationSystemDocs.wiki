# Introduction
SAS comes with a very large set of experiments that all provide various ways to facilitate ablation. These are designed to support a wide range of file types and abilities, and not all are compatible with every machine. A brief summary of each experiment will be given here.

# Circumcenter
This experiment is used to find the center of any circular ablation surface (most commonly some sort of silicon wafer). The flat checkboxes allow one to select which side a wafer flat is on, if there is one. The system then uses the confocal sensor to scan outwards from the starting point to the edges, eventually calculating the boundary of the circular area.
# G-Code
The G-Code experiment treats the SAS as essentially a large CNC machine and enables the use of G-Codes to control the stage and laser power. 

*Figure 1: The G-Code Experiment GUI*    
<img src="https://github.com/user-attachments/assets/99c58835-928b-4eef-8913-939ade778b72" width=600/>

## Principles
The G-Code experiment works by parsing a file and creating a multi-dimensional spline interpolation of all of the points. The PI stage specifically supports an automated spline interpolation of many points, which is the main purpose of this experiment. However, it will work with non-PI stages as well, albeit much slower. Because movements must frequently be interrupted by other commands (i.e. adjusting laser power, fixing focus) the entire G-Code file is not executed at once. Rather, a movement queue is constructed which contains the next several movements for the stage to complete. The movement queue will be executed (performed by the stage) every time a non-movement instruction is reached, or after a set number of movement instructions have been parsed (default is 50 for PI stage, 1 for others as they do not support spline movements). In other words, the PI stage will execute 50 movements at a time unless interrupted by a non-movement command, and the other stages will execute one movement at a time. 

If Pre-Scan is enabled, a scan of the surface to be ablated will be performed before any G-Code is executed. The dimensions of the surface will automatically be calculated based on the G-Code file. All of the G-Code Z movements will be erased and replaced with the correct Z height to map the G-Code pattern to the scanned surface. All of this is performed *before* any movements are executed, so it is important to note that running new scans during the experiment will not affect any G-Codes, unlike many other experiments. For G-Code files of more than about 100,000 lines the mapping surface can take considerable time.

## Interface
The G-Code interface supports the following inputs:
- **Rotation X1, X2, Y1, Y2**: Often, G-Code patterns need to be aligned to specific features already present on a wafer. These fields can be used to rotate a G-Code file to fit these specific features. First, two features are chosen. The *expected* coordinates are entered into these fields in the form of (X1, Y1) (X2, Y2) (units are in mm). When the experiment is run, SAS will automatically move to each of the two coordinates and wait for user input. The user can then move laser with the keyboard (see keyboard controls) and find the *actual* values of the coordinates using the frontside camera. The system will then automatically calculate and display the rotation angle needed, and scale all of the G-Code commands accordingly. If these fields are left blank, no rotation will be performed.
- **Repetitions**: Many times, a G-Code file needs to ablate over multiple passes to prevent thermal damage from high powers and enable a clean ablation free of metal redeposition. This field allows the user to specify a number of times to repeat the entire G-Code file. Leave blank for default, which is one repetition. 
- **Delay at Each Step**: If specified, this allows for the laser to dwell each time the movement queue is cleared (see above explanation). This will allow some complex spline movements to adequately finish before the laser continues on to the next one. Units are seconds.
- **Select File**: Allows for the selection of a G-Code file to ablate.
- **Calculate Rotation Only**: If a file is selected and the rotation fields are filled, this will calculate the rotation of a G-Code file using the process described above. This will then be saved to a new file, entitled `[SELECTED_FILENAME]_rotated.gcode`.

## Supported commands
The following is a list of G-Code commands currently supported by SAS. Due to the technical limits of laser ablation, the whole set of G-Codes are not supported. Unsupported G-Codes in files will simply be ignored, and a warning will be printed to the log.
- **G0, G1, X Y**: Movement commands are supported using the usual syntax for G-Code. Additionally, a reduced movement syntax is supported for space reasons. The reduced syntax consists of `X [num] Y [num]` where num is the X and Y coordinate desired, respectively.
- **M05**: Turns the laser output off.
- **M03**: Turns the laser output on.
- **V:** Follows the syntax of `V: [voltage level]` which must be between 0 and 5. This sets the laser output to the respective voltage.
- **G43**: Uses the confocal to bring the surface back into focus at the specified point. If Pre-Scan was enabled, this does not affect any future G-Codes and is therefore superfluous. However, if Live-Scan is enabled, all future G-Codes will be executed at the Z height found by the confocal when refocusing, until another G43 command is run. This can be extremely useful where G-Code is used to ablate a few select features across a large area. Insert G43 commands every time there is likely to be a large change in surface depth.
- **P28**: When this command is executed, the laser will pause ablation and wait for the user to select 'Yes' on a dialog box for ablation to begin again. This can be useful for transparent surfaces that the confocal cannot adequately track, as a manual alternative to G43.
- **G4 S**: This command follows the syntax of `G4 S[num]`. This command will cause the ablation system to wait at this command for num seconds, and then resume ablation. This command is also useful because it automatically executes the movement queue before running. Thus, a command of G4 S0 will execute a spline of the preceding 50 movement commands (or less) and then continue. In G-Code commands with many sharp turns that may interfere with spline interpolation, this can be a useful way of breaking up discrete lines.
- **M220 S**: This command follows the syntax of `M220 S[speed]`. Speed must be a number between 0 and 100. This will set the stage to execute commands at the relative speed, 100 being the maximum and 0 being the minimum. Does nothing on the Thorlabs stage.

# Ablation Mark
Ablation Mark is one of the simplest experiments, used to ablate simple rectangles using the galvo only (system must have a galvo to use this experiment). It is mostly used for calibration of the galvo. 

*Figure 2: The Ablation Mark Interface*     
<img src="https://github.com/user-attachments/assets/84d2d5ed-02f1-4cb7-aab5-3483e6cba9d9" width=600/>

## Interface
- **Width**: The width of the rectangle to ablate (in microns)
- **Height**: The height of the rectangle to ablate (in microns)
- **Speed**: How fast to perform the ablation. Essentially identical to laser kerf. Higher laser kerfs ablate more material at a time, leading to faster ablation times at the expense of feature size. This number must be an integer (not true of other experiments that specify kerf).
- **Ablate Full Power**: Deprecated in favor of the universal **Run Exp** button. 
- **Prepare Ablation**: Deprecated
- **Confocal**: Use the confocal sensor to focus before ablation (disabled by default)


