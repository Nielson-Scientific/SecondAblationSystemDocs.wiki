# Introduction to Second Ablation System
Second Ablation System (hereafter referred to as SAS) is a powerful software tool used to control both the laser ablation and LACE (Laser-Assisted Chemical Etching) tools. It provides automated calibration, fabrication tools, and the ability to remote control the machines using a keyboard. This page describes the process required to setup SAS on a new computer. In general, SAS is designed to work on two types of machines:
- Personal Computers (for training and development)
- Control Computers (for controlling laser hardware directly)

Both of these setup processes will be described here. 

# PC Quick Setup
## Repository Cloning
First, clone the repository by clicking on the green **Clone** button on the main page of the repo. Then, copy the SSH link listed directly below to a clipboard.

*Note: You will need to have permissions added to access the repo and SSH authentication setup in GitHub. For more information, visit the [GitHub help page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) on setting up SSH* 

<img src="https://github.com/user-attachments/assets/ac8c42a7-c39a-4703-8de9-c30f1544cbb7" alt="GitHub" width="700"/>

## Python Setup
### Setup with VSCode (Recommended)
If you are using VSCode to manage the repository (**highly recommended**), use Ctrl+Shift+P to open the Command Pallet. Type 'Python: Create Environment' and click on the corresponding option. This will automatically create and activate a Python virtual environment on your computer. You can confirm this by looking at the bottom status bar of VSCode. You should see '.venv' displayed on the lower right corner. 

### Manual Setup
Next, you will need to create a Python virtual environment. Ensure Python is installed on your computer, at least version 3.12. Create and activate a Python virtual environment by opening a terminal and running the following commands:

**Windows:**
```
py.exe -m venv .venv # May be python3.exe depending on setup
./.venv/Scripts/activate.exe
```
**Linux:**
```
python -m venv .venv
source ./.venv/bin/activate
```

## Installing Dependencies
Now that the Python virtual environment is setup, run the setup script which will install all necessary dependencies and create an initial configuration file. If you are using VSCode, you can open a terminal in the virtual environment with the shortcut Ctrl+Shift+`. 
```
./config/basic_setup.sh`
```
With Windows, it is more preferable to just copy and paste the script into the terminal. Ensure you are in the root directory (SecondAblationSystem). You should see a series of installer bars display and then a new 'settings.cfg' file in the root directory. 

## Verify Configuration File (PC Only)
The script should have created a 'settings.cfg' file in the root directory. This is the main configuration file, which is used to control all of the user-adjustable settings of SAS. Ensure that there is a line at the top that says `Hardware = False`. This will ensure that when the application launches, it will not attempt to connect to any equipment. Optionally, the STAGE parameter can also be set. This will force the application to behave as if it is connected to a particular piece of machinery. The two options currently supported are 'PI' and 'Thorlabs'. 

# Machine Setup
Setup for controlling an actual machine requires several additional steps. First perform all the setup steps for PC configuration, except the last (Verify Configuration File). Then continue the guide from this point

## Install necessary stage libraries
The stage is the part of the machine that moves the samples. At the moment, two stages are supported: the PI stage by ACS Motion and the Thorlabs stage. These will be referred to as 'Thorlabs' and 'PI'. The ACS Motion libraries are called SPiiPlusPython and ACS Suite and are not provided on this Wiki currently for licensing reasons, but contact a member of the lab to retrieve them.

For Thorlabs, I do not know.
## *Note: adding a new stage*

If you are trying to add a new stage that has not been configured before, you will need to implement a StageControl class for it. In src/Controllers/StageControl there is an abstract class called StageControl.py. Implementing this class will enable the software to interface with your stage. You will also have to do a global search for everywhere the STAGE variable is used throughout code. This is imported from settings.cfg at launch, and software uses this to determine which stage to import and which features each stage supports. You will need to add your stage everywhere as an option and provide a string in settings.cfg by which your stage can be identified.


## Setup Configuration File
The settings.cfg file has a multitude of parameters that will need to be configured to your system. The easiest way to set up the configuration file is by using the GUI settings menu. Create a new file called settings.cfg in the root directory if none exists, or empty the current file if it does. At the top add the line `HARDWARE = False`. This will allow you to launch the application without error. Once you have launched SAS, you will see a large button at the bottom labeled 'Settings'. Clicking this button will launch the configuration interface. 

<img src="https://github.com/user-attachments/assets/76725a6b-5dd6-4735-9b23-660149d9c959" alt="The settings menu" width="700" />

For detailed information on configuring settings, please see the "Configuration" Wiki page.
