# Introduction
The following is a list of Gcode commands that are supported by SecondAblationSystem. Some of these are exclusive to LACE or SAS, these are identified when applicable. Variables in Gcode are indicated with square brackets []. When writing an actual Gcode line, the square brackets should not be included. For example, `G0 X[x_pos] Y[y_pos]` shows that the variable after X and Y should be the X and Y positions. A line of Gcode could be written `G0 X5 Y5`.

# List of Gcode commands

## G commands (movement and ablation)
- `G0 X[x_pos] Y[y_pos] Z[z_pos]`: Move the stage to x_pos, y_pos, z_pos coordinates with the laser off. If any of the parameters are omitted, then the stage does not move that axis. For example, `G0 X5 Y5` would move both X and Y to +5mm from the origin, but the Z coordinate would remain the same.
- `G1 X[x_pos] Y[y_pos] Z[z_pos]`: Move the stage to the set coordinates with the laser on. This syntactically works in the same way as a G0 command.
- `G4 S[time]`: Dwell (wait) for `time` number of seconds. This can be a fraction, i.e. `G4 S0.5` waits for half a second.
- `G43`: Refocus. Tells the laser to check the surface and return to a focus point. Mainly used during live scan. *Note: SAS only*
- `G81 D[diameter]`: Drill a hole with specified diameter. This will use the galvo to ablate a circle heavily in this area with the diameter specified. *Note: This only works on the SAS system*.
- `G82`: Not currently implemented, do not use.

## M commands (peripheral and device control)
- `M3`: Toggle laser on. 
- `M4 V[voltage]`. Adjusts laser power to `voltage` volts.
- `M5`: Toggle laser off.
- `M220 S[speed]`: Sets the ablation/movement speed to `speed` mm/s.
- `M800 V[voltage]`: Sets the voltage bias to `voltage` volts. *Note: LACE only*
- `M801 S1`: Enables voltage biasing output. *Note: LACE only*
- `M801 S0`: Disables voltage biasing output. *Note: LACE only*
- `M802`: Reads the current from the voltage biasing to the log. *Note: LACE only*

## P commands
- `P0`: Disables water flow. *Note: LACE only*
- `P1




