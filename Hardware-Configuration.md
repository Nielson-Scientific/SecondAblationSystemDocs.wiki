# Introduction
SAS will need to be configured to your unique hardware. At the moment, two main hardware tiers are supported: The PI stage and the Thorlabs stage. The PI stage approach is designed to be used with two MC DAQ systems for galvonometer and laser power control. The Thorlabs stage is much simpler and does not support many advanced features, such as galvo moves. This will be deprecated soon, as our company plans to switch to all PI stage components. Either way, each device should be setup with a `hardware.json` file in the configuration directory which will provide the basic information SAS needs to connect to hardware. In addition, the `settings.yaml` file should be set to either PI or Thorlabs mode. This is explained further in the global settings page.

# hardware.json
The following shows all of the possible options for a `hardware.json` file. Keep in mind that all of these do not need to be implemented. Also remember that comments are not an official part of the JSON standard and thus the below template should not be directly copy-pasted into your config directory. Instead, sample JSON files are available in the config directory of this repo.

```
{
    "confocal_ip": "10.10.10.15", // IP address for confocal. Set to null if there is no confocal sensor
    "laser_control_daq_id": "20BF9C2", // The serial number of the MC DAQ used for power control. If there is no MC DAQ, do not include this key.
    "galvo_daq_id": "2229B08", // The serial number of the MC DAQ used for galvo control. If there is no galvo, do not include this key. Also ensure that settings.yaml is set to Thorlabs if no galvo is used.
    "alignment_enabled": true, // Enables the beam alignment system. If there is no beam alignment system, set this to false.


// An array of 4 values, either 1 or -1, for reversing motor directions in beam alignment as necessary. 
//The order is top x, top y, bottom x, bottom y. If a motor is moving in the wrong direction, negate its value here.
    "alignment_motor_directions": [ 
        -1,
        -1,
        1,
        1
    ],

// The camera IDs of the Vimba cameras used in beam alignment. No other cameras are supported at this time.
    "alignment_camera_ids": {
        "top": "DEV_1AB22C04DB25",
        "bottom": "DEV_1AB22C05E3FB"
    },

// The positions for alignment. These can be calculated with the camera alignment tool in the scripts folder.
// The order is top_X, top_y, bottom_x, bottom_y
    "alignment_position": [
        1222,
        986,
        1186,
        724
    ],

// The IP address of the Newport picomotor controller used for beam alignment.
    "alignment_ip": "10.0.0.2",

// The order that the motors are plugged into the controller. The order is the same as the alignment_position
    "alignment_motors": [
        2,
        1,
        3,
        4
    ],

// For the PI stage, this maps port numbers on the controller to axes. H, V, and D are all deprecated names for X, Y, and Z, and should be set to the same axis for each.
    "stage_motor_ids": {
        "X": 1,
        "Y": 0,
        "Z": 2,
        "H": 1,
        "V": 0,
        "D": 2
    },

// Setting this to false disables all forms of laser power control. Useful in some experiments if the laser
// is being controlled externally.
    "laser_enabled": false,

// For the PI stage, this is the IP of the stage controller.
    "stage_ip": "10.0.0.100",

// For microscopic views and measurements, this is the Vimba camera ID for the frontside camera.
    "frontside_camera_id": "DEV_1ABC02XXXX",

// If an Agilent serial connection is used for laser power control, this is the port
    "agilent_serial_port": "COM3",

// If an MC DAQ system is being used for laser power control, the following parameters are necessary.
    "laser_control_daq_ditigal_channel": 7,
    "laser_control_daq_analog_channel": 0,
    "laser_control_daq_use_voltage_workaround": false, // set to true for Carbide lasers

// The following is used only for Thorlabs stages:
    "thorlabs_serial_numbers": {
         "X": "12345",
         "Y": "12234",
         "Z": "1234322"
      }
}