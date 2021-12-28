## XP11 Commands
Each aircraft module will implement a standardized set of commands that will perform the same functionality (if available from the addon) and make it usable by assigning to keyboard shortcuts or hardware buttons/knobs.

| XP11 Command | Command Description | Remarks |
| :-- | :-- | :-- |
| kp/xsp/lights/beacon_switch_on | Anti-Collision Lights On | Turn all anti-collision lights or beacons on |
| kp/xsp/lights/beacon_switch_off | Anti-Collision Lights Off | Turn all anti-collision lights or beacons off |
| kp/xsp/lights/beacon_switch_tgl | Anti-Collision Lights Toggle | Toggle state of all anti-collision lights or beacons |
| kp/xsp/lights/dome_switch_on	 | Dome Lights On |  |
| kp/xsp/lights/dome_switch_off	 | Dome Lights Off				 |  |
| kp/xsp/lights/dome_switch_tgl	 | Dome Lights Toggle			 |  |
| kp/xsp/lights/nav_switch_on		 | Position Lights On			 |  |
| kp/xsp/lights/nav_switch_off	 | Position Lights Off			 |  |
| kp/xsp/lights/nav_switch_off	 | Position Lights Toggle inop	 | there is no toggle possible in the Zibo |
| kp/xsp/lights/strobe_switch_on	 | Strobe Lights On			 |  |
| kp/xsp/lights/strobe_switch_off | Strobe Lights Off			 |  |
| kp/xsp/lights/strobe_switch_tgl | Strobe Lights Toggle inop	 | there is no toggle possible in the Zibo |
| kp/xsp/lights/taxi_switch_on	 | Taxi Lights On				 |  |
| kp/xsp/lights/taxi_switch_off	 | Taxi Lights Off				 |  |
| kp/xsp/lights/taxi_switch_tgl	 | Taxi Lights Toggle			 |  |
| kp/xsp/lights/landing_switch_on | Landing Lights On			 |  |
| kp/xsp/lights/landing_switch_off | Landing Lights Off			 |  |
| kp/xsp/lights/landing_switch_tgl | Landing Lights Toggle inop	 | there is no toggle possible in the Zibo |
| kp/xsp/lights/wing_switch_on	 | Wing Lights On				 |  |
| kp/xsp/lights/wing_switch_off	 | Wing Lights Off				 |  |
| kp/xsp/lights/wing_switch_tgl	 | Wing Lights Toggle inop		 | there is no toggle possible in the Zibo |
| kp/xsp/lights/wheel_switch_on	 | Wheel Lights On				 |  |
| kp/xsp/lights/wheel_switch_off	 | Wheel Lights Off			 |  |
| kp/xsp/lights/wheel_switch_tgl	 | Wheel Lights Toggle inop	 | there is no toggle possible in the Zibo |
| kp/xsp/lights/logo_switch_on	 | Logo Lights On				 |  |
| kp/xsp/lights/logo_switch_off	 | Logo Lights Off				 |  |
| kp/xsp/lights/logo_switch_tgl	 | Logo Lights Toggle			 |  |
| kp/xsp/lights/rwyto_switch_on	 | Runway Lights On			 |  |
| kp/xsp/lights/rwyto_switch_off | Runway Lights Off			 |  |
| kp/xsp/lights/rwyto_switch_tgl | Runway Lights Toggle		 |  |
| kp/xsp/systems/parking_brake_on | Parking Brake On			 |  |
| kp/xsp/systems/parking_brake_off | Parking Brake Off			 |  |
| kp/xsp/systems/parking_brake_tgl | Parking Brake Toggle		 |  |
| kp/xsp/systems/gears_up | Gears Up					 |  |
| kp/xsp/systems/gears_down | Gears Down |  |
| kp/xsp/systems/gears_off		 | Gears OFF | Only with some Boeing aircraft (737) |
| kp/xsp/systems/all_alt_std		 | ALTS STD/QNH toggle			 |  |
| kp/xsp/systems/baro_mode_tgl	 | Baro inch/mb toggle			 |  |
| kp/xsp/systems/all_baro_down	 | All baro down				 |  |
| kp/xsp/systems/all_baro_up		 | All baro up					 |  |
| kp/xsp/controls/flaps_up		 | Flaps 1 Up					 |  |
| kp/xsp/controls/flaps_down		 | Flaps 1 Down				 |  |
| kp/xsp/controls/pitch_trim_up	 | Pitch Trim Up				 |  |
| kp/xsp/controls/pitch_trim_down | Pitch Trim Down				 |  |
| kp/xsp/engines/reverse_on		 | Reverse Thrust on			 |  |
| kp/xsp/engines/reverse_off		 | Reverse Thrust off			 |  |
| kp/xsp/autopilot/both_fd_tgl	 | All FDs Toggle				 |  |
| kp/xsp/autopilot/bc_tgl			 | Toggle Reverse Appr			 |  |
| kp/xsp/autopilot/ap_tgl			 | Toggle A/P 1				 |  |
| kp/xsp/autopilot/alt_tgl		 | Toggle Altitude				 |  |
| kp/xsp/autopilot/hdg_tgl		 | Toggle Heading				 |  |
| kp/xsp/autopilot/nav_tgl		 | Toggle Nav					 |  |
| kp/xsp/autopilot/app_tgl		 | Toggle Approach				 |  |
| kp/xsp/autopilot/vs_tgl			 | Toggle Vertical Speed		 |  |
| kp/xsp/autopilot/ias_tgl		 | Toggle IAS					 |  |
| kp/xsp/autopilot/toga_press		 | Press Left TOGA				 |  |
| kp/xsp/autopilot/at_tgl			 | Toggle A/T					 |  |
| kp/xsp/autopilot/at_arm			 | Arm A/T						 |  |
| kp/xsp/autopilot/at_off			 | A/T OFF						 |  |

## Honeycomb Alpha & Bravo Integration
All modules also integrate with the Honeycomb yoke and throttle unit.
There are some special commands for the Honeycomb integration:

| XP11 Command | Command Description | Remarks |
| :-- | :-- | :-- 
| kp/xsp/bravo_mode_alt | Bravo AP Mode ALT | Switches to ALT mode on the Bravo selector |
| kp/xsp/bravo_mode_vs | Bravo AP Mode VS | Switches to VS mode on the Bravo selector |
| kp/xsp/bravo_mode_hdg | Bravo AP Mode HDG | Switches to HDG mode on the Bravo selector |
| kp/xsp/bravo_mode_crs | Bravo AP Mode CRS | Switches to CRS mode on the Bravo selector |
| kp/xsp/bravo_mode_ias | Bravo AP Mode IAS | Switches to IAS mode on the Bravo selector |
| kp/xsp/bravo_knob_up | Bravo AP Knob Up | Generic Up/Increase turn knob right |
| kp/xsp/bravo_knob_dn | Bravo AP Knob Down | Generic Up/Increase turn knob left |
| kp/xsp/bravo_layer_multi | Bravo Layer MULTI | Switch to KPCrew's special multipurpose mode |
| kp/xsp/bravo_layer_ap | Bravo Layer A/P | Switch to A/P mode for A/P panel part of Bravo |
| kp/xsp/bravo_fine | Bravo Fine | Switch to fine increase/decrease for up/down |
| kp/xsp/bravo_coarse | Bravo Coarse | Switch to coarse increase/decrease for up/down |
| kp/xsp/bravo_button_hdg | Bravo HDG Button | A/P Heading mode |
| kp/xsp/bravo_button_nav | Bravo NAV Button | A/P Navigation mode |
| kp/xsp/bravo_button_apr | Bravo APR Button | A/P Approach mode |
| kp/xsp/bravo_button_rev | Bravo REV Button | A/P Reverse Appoach mode (not used) |
| kp/xsp/bravo_button_alt | Bravo ALT Button | A/P Altitude mode |
| kp/xsp/bravo_button_vsp | Bravo VSP Button | A/P Vertical Speed mode |
| kp/xsp/bravo_button_ias | Bravo IAS Button | A/P Indicated Airspeed mode |
| kp/xsp/bravo_button_ap | Bravo Autopilot Button | A/P Engage/disengage Autopilot button |

Each aircraft module implements a function that will light the annunciators and other lights on the Bravo Throttle unit. The exact assignments of the lights depends on the respective aircraft addon.

To use this functionality use the Honeycomb Configurator for X-Plane 11 and load the two profiles provided under the Aircraft folder. You also need to add the Honeycomb AFC plugin in XP...\Resources\plugins folder. Also create a new joystick profile for the aircraft addon which only assigns axes to the Alpha or Bravo.