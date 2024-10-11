# Introduction
SAS comes with a very large set of experiments that all provide various ways to facilitate ablation. These are designed to support a wide range of file types and abilities, and not all are compatible with every machine. A brief summary of each experiment will be given here.

# Circumcenter
This experiment is used to find the center of any circular ablation surface (most commonly some sort of silicon wafer). The flat checkboxes allow one to select which side a wafer flat is on, if there is one. The system then uses the confocal sensor to scan outwards from the starting point to the edges, eventually calculating the boundary of the circular area.


# Ablation Mark
Ablation Mark is one of the simplest experiments, used to ablate simple rectangles using the galvo only (system must have a galvo to use this experiment). It is mostly used for calibration of the galvo. 

## Interface
- **Width**: The width of the rectangle to ablate (in microns)
- **Height**: The height of the rectangle to ablate (in microns)
- **Speed**: How fast to perform the ablation. Essentially identical to laser kerf. Higher laser kerfs ablate more material at a time, leading to faster ablation times at the expense of feature size. This number must be an integer (not true of other experiments that specify kerf).
- **Ablate Full Power**: Deprecated in favor of the universal **Run Exp** button. 
- **Prepare Ablation**: Deprecated
- **Confocal**: Use the confocal sensor to focus before ablation (disabled by default)

*Figure 2: The Ablation Mark Interface*     
<img src="https://github.com/user-attachments/assets/84d2d5ed-02f1-4cb7-aab5-3483e6cba9d9" width=600/>


# Power Grid
This experiment is designed to allow for ablating a grid of points or lines at a series of powers, mainly for testing purposes.

## Interface
- **Starting Voltage**: The resulting grid will use this as the minimum voltage.
- **Ending Voltage**: The resulting grid will use this as the maximum voltage.
- **X Points**: The number of points on the grid in the X direction.
- **Y Points**: The number of points on the grid in the Y direction.
- **Spacing um**: The spacing between points (in microns).
- **Delay ms**: The dwell at each point (in milliseconds). The laser will move to each point and then ablate at that voltage for the specified amount of dwell time
- **Stage Motions**: Deprecated
- **All other controls**: Not currently supported

*Figure 3: The Power Grid Interface*     
<img src="https://github.com/user-attachments/assets/30d68876-5d0f-400e-9a96-4b1e5550a073" width=600/>

# Laser Lathe
*To be added in the near future*
