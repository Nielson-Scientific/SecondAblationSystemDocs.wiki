The G-Code experiment treats the SAS as essentially a large CNC machine and enables the use of G-Codes to control the stage and laser power. 

*Figure 1: The G-Code Experiment GUI*    
<img src="https://github.com/user-attachments/assets/99c58835-928b-4eef-8913-939ade778b72" width=600/>

# Principles
The G-Code experiment works by parsing a file and creating a multi-dimensional spline interpolation of all of the points. The PI stage specifically supports an automated spline interpolation of many points, which is the main purpose of this experiment. However, it will work with non-PI stages as well, albeit much slower. Because movements must frequently be interrupted by other commands (i.e. adjusting laser power, fixing focus) the entire G-Code file is not executed at once. Rather, a movement queue is constructed which contains the next several movements for the stage to complete. The movement queue will be executed (performed by the stage) every time a non-movement instruction is reached, or after a set number of movement instructions have been parsed (default is 50 for PI stage, 1 for others as they do not support spline movements). In other words, the PI stage will execute 50 movements at a time unless interrupted by a non-movement command, and the other stages will execute one movement at a time. 

If Pre-Scan is enabled, a scan of the surface to be ablated will be performed before any G-Code is executed. The dimensions of the surface will automatically be calculated based on the G-Code file. All of the G-Code Z movements will be erased and replaced with the correct Z height to map the G-Code pattern to the scanned surface. All of this is performed *before* any movements are executed, so it is important to note that running new scans during the experiment will not affect any G-Codes, unlike many other experiments. For G-Code files of more than about 100,000 lines the mapping surface can take considerable time.

# Interface
The G-Code interface supports the following inputs:
- **Rotation X1, X2, Y1, Y2**: Often, G-Code patterns need to be aligned to specific features already present on a wafer. These fields can be used to rotate a G-Code file to fit these specific features. First, two features are chosen. The *expected* coordinates are entered into these fields in the form of (X1, Y1) (X2, Y2) (units are in mm). When the experiment is run, SAS will automatically move to each of the two coordinates and wait for user input. The user can then move laser with the keyboard (see keyboard controls) and find the *actual* values of the coordinates using the frontside camera. The system will then automatically calculate and display the rotation angle needed, and scale all of the G-Code commands accordingly. If these fields are left blank, no rotation will be performed.
- **Repetitions**: Many times, a G-Code file needs to ablate over multiple passes to prevent thermal damage from high powers and enable a clean ablation free of metal redeposition. This field allows the user to specify a number of times to repeat the entire G-Code file. Leave blank for default, which is one repetition. 
- **Delay at Each Step**: If specified, this allows for the laser to dwell each time the movement queue is cleared (see above explanation). This will allow some complex spline movements to adequately finish before the laser continues on to the next one. Units are seconds.
- **Select File**: Allows for the selection of a G-Code file to ablate.
- **Calculate Rotation Only**: If a file is selected and the rotation fields are filled, this will calculate the rotation of a G-Code file using the process described above. This will then be saved to a new file, entitled `[SELECTED_FILENAME]_rotated.gcode`.

# Supported commands
The following is a list of G-Code commands currently supported by SAS. Due to the technical limits of laser ablation, the whole set of G-Codes are not supported. Unsupported G-Codes in files will simply be ignored, and a warning will be printed to the log.
```
G - Commands
    G00 - Move with Laser Off
    G01 - Move with Laser On
    G04 - Dwell [Parameter S - dwell time in seconds]
    G43 - Refocus
    G81 - drill [Parameters: D - Diameter (mm), S - Steps(Steps optional, defaults to 1000)]
    G82 - Rectangle

M - Commands
    M03 - Laser On
    M04 - Set Voltage [Parameters: V (Voltage, 0-5V)]
    M05 - Laser Off
    M11 - Set Laser Frequency [Parameters: F (Frequency in kHz)]
    M220 - Speed [Parameters: S (mm/s)]
    M800 - Set Keithley VB Voltage [Parameters: V (Voltage)]
    M801 - Set Keithley VB Output (Toggle On/Off) [Parameters: O (Output)]
    M802 - Set Keithley VB Current (appears to be broken / not implemented)


P - Commands
    P0 - Water On
    P1 - Water Off
    P10 - Air Off
    P11 - Air On
    P28 - Wait for user
```