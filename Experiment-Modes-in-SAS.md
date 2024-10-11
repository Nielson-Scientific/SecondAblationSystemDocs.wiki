# Introduction
SAS comes with a very large set of experiments that all provide various ways to facilitate ablation. These are designed to support a wide range of file types and abilities, and not all are compatible with every machine. A brief summary of each experiment will be given here.

# Circumcenter
This experiment is used to find the center of any circular ablation surface (most commonly some sort of silicon wafer). The flat checkboxes allow one to select which side a wafer flat is on, if there is one. The system then uses the confocal sensor to scan outwards from the starting point to the edges, eventually calculating the boundary of the circular area.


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


