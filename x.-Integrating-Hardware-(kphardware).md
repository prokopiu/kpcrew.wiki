# kphardware Script & Modules
## Introduction
I have separated the hardware functions from the kpcrew functionality to be more flexible. You can download kphardware as a secondary ZIP file if you do not want to use KPCrew. It uses a subset of the modules of KPCrew and you have to make sure that when you update kphardware while also using KPCrew to keep both the same version. KPCrew ZIP contains the latest kphardware. If you want to use KPCrew but NOT kphardware then rename the **kphardware.lua** file in the Scripts folder of FlyWithLua. 

Install kphardware in the same way as KPCrew. The kphardware.lua in the Scripts folder of FlyWithLua and the kpcrew folder in the Modules folder of FlyWithLua, overwriting all older versions.

The kphardware scripts adds a number of XP11 commands and also datarefs which can be used for hardware such as the Honeycomb yoke and throttle. As any supported aircraft will implement the same commands/datarefs it is enough to create a common profile and use it for all supported addons.

## XP11 Commands
Each aircraft module will implement a standardized set of commands that will perform the same functionality (if available from the addon) and make it usable by assigning to keyboard shortcuts or hardware buttons/knobs.

| XP11 Command | Command Description | Remarks |
| :-- | :-- | :-- |
| Lights | | |
| kp/xsp/lights/beacon_switch_on	 | Beacon Lights On			 | All anti-collision lights | 
| kp/xsp/lights/beacon_switch_off	 | Beacon Lights Off		 |  | 
| kp/xsp/lights/beacon_switch_tgl	 | Beacon Lights Toggle		 |  | 
| kp/xsp/lights/position_switch_on	 | Position Lights On		 |  | 
| kp/xsp/lights/position_switch_off	 | Position Lights Off		 |  | 
| kp/xsp/lights/position_switch_tgl	 | Position Lights Toggle	 |  | 
| kp/xsp/lights/strobe_switch_on	 | Strobe Lights On			 |  | 
| kp/xsp/lights/strobe_switch_off	 | Strobe Lights Off		 |  | 
| kp/xsp/lights/strobe_switch_tgl	 | Strobe Lights Toggle		 |  | 
| kp/xsp/lights/taxi_switch_on		 | Taxi Lights On			 |  | 
| kp/xsp/lights/taxi_switch_off		 | Taxi Lights Off			 |  | 
| kp/xsp/lights/taxi_switch_tgl		 | Taxi Lights Toggle		 |  | 
| kp/xsp/lights/landing_switch_on	 | Landing Lights On		 | All landing lights | 
| kp/xsp/lights/landing_switch_off	 | Landing Lights Off		 |  | 
| kp/xsp/lights/landing_switch_tgl	 | Landing Lights Toggle	 |  | 
| kp/xsp/lights/wing_switch_on		 | Wing Lights On			 |  | 
| kp/xsp/lights/wing_switch_off		 | Wing Lights Off			 |  | 
| kp/xsp/lights/wing_switch_tgl		 | Wing Lights Toggle		 |  | 
| kp/xsp/lights/wheel_switch_on		 | Wheel Lights On			 |  | 
| kp/xsp/lights/wheel_switch_off	 | Wheel Lights Off			 |  | 
| kp/xsp/lights/wheel_switch_tgl	 | Wheel Lights Toggle		 |  | 
| kp/xsp/lights/logo_switch_on		 | Logo Lights On			 |  | 
| kp/xsp/lights/logo_switch_off		 | Logo Lights Off			 |  | 
| kp/xsp/lights/logo_switch_tgl		 | Logo Lights Toggle		 |  | 
| kp/xsp/lights/rwyto_switch_on		 | Runway Lights On			 | All Runway Turnoff lights | 
| kp/xsp/lights/rwyto_switch_off	 | Runway Lights Off		 |  | 
| kp/xsp/lights/rwyto_switch_tgl	 | Runway Lights Toggle		 |  | 
| kp/xsp/lights/instruments_on		 | Instrument Lights On		 | All instrument lights | 
| kp/xsp/lights/instruments_off		 | Instrument Lights Off	 |  | 
| kp/xsp/lights/instruments_tgl		 | Instrument Lights Toggle	 |  | 
| kp/xsp/lights/dome_switch_on		 | Cockpit Lights On		 | All cockpit lights | 
| kp/xsp/lights/dome_switch_off		 | Cockpit Lights Off		 |  | 
| kp/xsp/lights/dome_switch_tgl		 | Cockpit Lights Toggle	 |  | 
| General Systems |
| kp/xsp/systems/parking_brake_on	 | Parking Brake On			 |  | 
| kp/xsp/systems/parking_brake_off	 | Parking Brake Off		 |  | 
| kp/xsp/systems/parking_brake_tgl	 | Parking Brake Toggle		 |  | 
| kp/xsp/systems/gears_up			 | Gears Up					 |  | 
| kp/xsp/systems/gears_down			 | Gears Down				 |  | 
| kp/xsp/systems/gears_off			 | Gears OFF				 | If applicable | 
| kp/xsp/systems/all_alt_std		 | ALTS STD/QNH toggle		 |  | 
| kp/xsp/systems/baro_mode_tgl		 | Baro inch/mb toggle		 | If applicable | 
| kp/xsp/systems/all_baro_down		 | All baro down			 |  | 
| kp/xsp/systems/all_baro_up		 | All baro up				 |  | 
| Flight Controls | | |
| kp/xsp/controls/flaps_up			  | Flaps 1 Up				 |  | 
| kp/xsp/controls/flaps_down		  | Flaps 1 Down			 |  | 
| kp/xsp/controls/pitch_trim_up		  | Pitch Trim Up			 |  | 
| kp/xsp/controls/pitch_trim_down	  | Pitch Trim Down			 |  | 
| kp/xsp/controls/rudder_trim_left	  | Rudder Trim Left		 |  | 
| kp/xsp/controls/rudder_trim_right	  | Rudder Trim Right		 |  | 
| kp/xsp/controls/rudder_trim_center  | Rudder Trim Center		 |  | 
| kp/xsp/controls/aileron_trim_left	  | Aileron Trim Left		 |  | 
| kp/xsp/controls/aileron_trim_right  | Aileron Trim Right		 |  | 
| kp/xsp/controls/aileron_trim_center | Aileron Trim Center		 |  | 
| Engines | | |
| kp/xsp/engines/reverse_on			 | Reverse Thrust Toggle	 |  | 
| kp/xsp/engines/reverse_off		 | Reverse Thrust Toggle	 |  | 
| kp/xsp/engines/reverse_tgl		 | Reverse Thrust Toggle	 |  | 
| A/P MCP functions | | |
| kp/xsp/autopilot/both_fd_tgl		 | All FDs Toggle			 |  | 
| kp/xsp/autopilot/bc_tgl			 | Toggle Reverse Appr		 |  | 
| kp/xsp/autopilot/ap_tgl			 | Toggle A/P 1				 |  | 
| kp/xsp/autopilot/alt_tgl			 | Toggle Altitude Hold		 |  | 
| kp/xsp/autopilot/hdg_tgl			 | Toggle Heading Select	 |  | 
| kp/xsp/autopilot/nav_tgl			 | Toggle Nav Mode			 |  | 
| kp/xsp/autopilot/app_tgl			 | Toggle Approach			 |  | 
| kp/xsp/autopilot/vs_tgl			 | Toggle Vertical Speed	 |  | 
| kp/xsp/autopilot/ias_tgl			 | Toggle IAS/Speed mode	 |  | 
| kp/xsp/autopilot/toga_press		 | Press Left TOGA			 |  | 
| kp/xsp/autopilot/at_tgl			 | Toggle A/T				 |  | 
| kp/xsp/autopilot/at_arm			 | Arm A/T					 |  | 
| kp/xsp/autopilot/at_off			 | A/T OFF					 |  | 


## Honeycomb Alpha & Bravo Integration
All modules also integrate with the Honeycomb yoke and throttle unit.
There are some special commands for the Honeycomb integration:

| XP11 Command | Command Description | Remarks |
| :-- | :-- | :-- 
| kp/xsp/lights/beacon_switch_on	 | Beacon Lights On			 | All anti-collision lights | 
| kp/xsp/lights/beacon_switch_off	 | Beacon Lights Off		 |  | 
| kp/xsp/lights/beacon_switch_tgl	 | Beacon Lights Toggle		 |  | 
| kp/xsp/lights/position_switch_on	 | Position Lights On		 |  | 
| kp/xsp/lights/position_switch_off	 | Position Lights Off		 |  | 
| kp/xsp/lights/position_switch_tgl	 | Position Lights Toggle	 |  | 
| kp/xsp/lights/strobe_switch_on	 | Strobe Lights On			 |  | 
| kp/xsp/lights/strobe_switch_off	 | Strobe Lights Off		 |  | 
| kp/xsp/lights/strobe_switch_tgl	 | Strobe Lights Toggle		 |  | 
| kp/xsp/lights/taxi_switch_on		 | Taxi Lights On			 |  | 
| kp/xsp/lights/taxi_switch_off		 | Taxi Lights Off			 |  | 
| kp/xsp/lights/taxi_switch_tgl		 | Taxi Lights Toggle		 |  | 
| kp/xsp/lights/landing_switch_on	 | Landing Lights On		 | All landing lights | 
| kp/xsp/lights/landing_switch_off	 | Landing Lights Off		 |  | 
| kp/xsp/lights/landing_switch_tgl	 | Landing Lights Toggle	 |  | 
| kp/xsp/lights/wing_switch_on		 | Wing Lights On			 |  | 
| kp/xsp/lights/wing_switch_off		 | Wing Lights Off			 |  | 
| kp/xsp/lights/wing_switch_tgl		 | Wing Lights Toggle		 |  | 
| kp/xsp/lights/wheel_switch_on		 | Wheel Lights On			 |  | 
| kp/xsp/lights/wheel_switch_off	 | Wheel Lights Off			 |  | 
| kp/xsp/lights/wheel_switch_tgl	 | Wheel Lights Toggle		 |  | 
| kp/xsp/lights/logo_switch_on		 | Logo Lights On			 |  | 
| kp/xsp/lights/logo_switch_off		 | Logo Lights Off			 |  | 
| kp/xsp/lights/logo_switch_tgl		 | Logo Lights Toggle		 |  | 
| kp/xsp/lights/rwyto_switch_on		 | Runway Lights On			 | All Runway Turnoff lights | 
| kp/xsp/lights/rwyto_switch_off	 | Runway Lights Off		 |  | 
| kp/xsp/lights/rwyto_switch_tgl	 | Runway Lights Toggle		 |  | 
| kp/xsp/lights/instruments_on		 | Instrument Lights On		 | All instrument lights | 
| kp/xsp/lights/instruments_off		 | Instrument Lights Off	 |  | 
| kp/xsp/lights/instruments_tgl		 | Instrument Lights Toggle	 |  | 
| kp/xsp/lights/dome_switch_on		 | Cockpit Lights On		 | All cockpit lights | 
| kp/xsp/lights/dome_switch_off		 | Cockpit Lights Off		 |  | 
| kp/xsp/lights/dome_switch_tgl		 | Cockpit Lights Toggle	 |  | 
| General Systems | | |
| kp/xsp/systems/parking_brake_on	 | Parking Brake On			 |  | 
| kp/xsp/systems/parking_brake_off	 | Parking Brake Off		 |  | 
| kp/xsp/systems/parking_brake_tgl	 | Parking Brake Toggle		 |  | 
| kp/xsp/systems/gears_up			 | Gears Up					 |  | 
| kp/xsp/systems/gears_down			 | Gears Down				 |  | 
| kp/xsp/systems/gears_off			 | Gears OFF				 | If applicable | 
| kp/xsp/systems/all_alt_std		 | ALTS STD/QNH toggle		 |  | 
| kp/xsp/systems/baro_mode_tgl		 | Baro inch/mb toggle		 | If applicable | 
| kp/xsp/systems/all_baro_down		 | All baro down			 |  | 
| kp/xsp/systems/all_baro_up		 | All baro up				 |  | 

Each aircraft module implements a function that will light the annunciators and other lights on the Bravo Throttle unit. The exact assignments of the lights depends on the respective aircraft addon.

To use this functionality use the Honeycomb Configurator for X-Plane 11 and load the two profiles provided under the Aircraft folder. You also need to add the Honeycomb AFC plugin in XP...\Resources\plugins folder. Also create a new joystick profile for the aircraft addon which only assigns axes to the Alpha or Bravo.