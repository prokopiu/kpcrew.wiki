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
| kp/xsp/autopilot/n1_tgl			 | Toggle N1				 | N1 Boeing |
| kp/xsp/autopilot/lvlchg_tgl		 | Toggle Level Change		 | LVL CHG Boeing |
| kp/xsp/autopilot/vnav_tgl			 | Toggle VNAV				 | LNAV VNAV Boeing |
| kp/xsp/autopilot/lnav_tgl			 | Toggle LNAV				 | | 
| kp/xsp/autopilot/crs1_dn			 | CRS 1 decrease			 | | 
| kp/xsp/autopilot/crs1_up			 | CRS 1 increase			 | | 
| kp/xsp/autopilot/crs2_dn			 | CRS 2 decrease			 | | 
| kp/xsp/autopilot/crs2_up			 | CRS 2 increase			 | | 
| kp/xsp/autopilot/spd_dn			 | Speed decrease			 | | 
| kp/xsp/autopilot/spd_up			 | Speed increase			 | | 
| kp/xsp/autopilot/hdg_dn			 | Heading decrease		 | | 
| kp/xsp/autopilot/hdg_up			 | Heading increase		 | | 
| kp/xsp/autopilot/alt_dn			 | Altitude decrease		 | | 
| kp/xsp/autopilot/alt_up			 | Altitude increase		 | | 
| kp/xsp/autopilot/vsp_dn			 | Vertical Speed decrease	 | | 
| kp/xsp/autopilot/vsp_up			 | Vertical Speed increase	 | | 
| EFIS all captain side | | |
| kp/xsp/efis/map_zoom_dn			 | EFIS Map Zoom In			 | |
| kp/xsp/efis/map_zoom_up			 | EFIS Map Zoom Out		 | |
| kp/xsp/efis/map_mode_dn			 | EFIS Map Mode Left		 | |
| kp/xsp/efis/map_mode_up			 | EFIS Map Mode Right		 | |
| kp/xsp/efis/ctr_toggle			 | EFIS CTR Toggle			 | CTR Boeing |
| kp/xsp/efis/tfc_toggle			 | EFIS TFC Toggle			 | |
| kp/xsp/efis/wxr_toggle			 | EFIS Weather Toggle		 | |
| kp/xsp/efis/sta_toggle			 | EFIS STA Toggle			 | STA Boeing / VOR DFLT |
| kp/xsp/efis/wpt_toggle			 | EFIS WPT Toggle			 | WPT / FIX |
| kp/xsp/efis/apt_toggle			 | EFIS Airport Toggle		 | |
| kp/xsp/efis/dat_toggle			 | EFIS DATA Toggle			 | DATA Boeing |
| kp/xsp/efis/pos_toggle			 | EFIS POS Toggle			 | POS Boeing / NAV DFLT |
| kp/xsp/efis/ter_toggle			 | EFIS Terrain Toggle		 | |
| kp/xsp/efis/fpv_toggle			 | EFIS FPV Toggle			 | FPV Boeing |
| kp/xsp/efis/mtr_toggle			 | EFIS FPV Toggle			 | MTRS Boeing |
| kp/xsp/efis/mins_type_dn			 | EFIS Mins Type Knob Left	 | MINS type Boeing RADIO/BARO |
| kp/xsp/efis/mins_type_up			 | EFIS Mins Type Knob Right | |
| kp/xsp/efis/mins_toggle			 | EFIS Minimums Reset		 | MINS RESET/ON OFF Boeing |
| kp/xsp/efis/mins_dn				 | EFIS Minimums Down		 | MINS SET or DH/DA |
| kp/xsp/efis/mins_up				 | EFIS Minimums Up			 | |
| kp/xsp/efis/voradf_1_dn			 | EFIS VORADF1 Down/Left	 | VOR/ADF 1 |
| kp/xsp/efis/voradf_1_up			 | EFIS VORADF1 Up/Right	 | |
| kp/xsp/efis/voradf_2_dn			 | EFIS VORADF2 Down/Left	 | VOR/ADF 2 |
| kp/xsp/efis/voradf_2_up			 | EFIS VORADF2 Up/Right	 | |
## Honeycomb Alpha & Bravo Integration
All modules also integrate with the Honeycomb yoke and throttle unit.
There are some special commands for the Honeycomb integration:

| XP11 Command | Command Description | Remarks |
| :-- | :-- | :-- 
| Honeycomb Alpha | | |
| kp/xsp/alpha/ALT_on				 | Alpha ALT On		| |
| kp/xsp/alpha/ALT_off				 | Alpha ALT Off	| |
| kp/xsp/alpha/BAT_on				 | Alpha BAT On		| |
| kp/xsp/alpha/BAT_off				 | Alpha BAT Off	| |
| kp/xsp/alpha/AVIONICS_BUS1_on		 | Alpha AVIONICS BUS1 On	| |
| kp/xsp/alpha/AVIONICS_BUS1_off	 | Alpha AVIONICS BUS1 Off	| |
| kp/xsp/alpha/AVIONICS_BUS2_on		 | Alpha AVIONICS BUS2 On	| |
| kp/xsp/alpha/AVIONICS_BUS2_off	 | Alpha AVIONICS BUS2 Off	| |
| kp/xsp/alpha/BCN_on				 | Alpha BCN On		 | |
| kp/xsp/alpha/BCN_off				 | Alpha BCN Off	 | |
| kp/xsp/alpha/LAND_on				 | Alpha LAND on	 | |
| kp/xsp/alpha/LAND_off				 | Alpha LAND off	 | |
| kp/xsp/alpha/TAXI_on				 | Alpha TAXI On	 | |
| kp/xsp/alpha/TAXI_off				 | Alpha TAXI Off	 | |
| kp/xsp/alpha/NAV_on				 | Alpha NAV On		 | |
| kp/xsp/alpha/NAV_off				 | Alpha NAV Off	 | |
| kp/xsp/alpha/STROBE_on			 | Alpha STROBE On	 | |
| kp/xsp/alpha/STROBE_off			 | Alpha STROBE Off	 | |
| kp/xsp/alpha/MAGNETO_OFF			 | Alpha MAGNETO OFF | |
| kp/xsp/alpha/MAGNETO_R			 | Alpha MAGNETO R	 | |
| kp/xsp/alpha/MAGNETO_L			 | Alpha MAGNETO L	 | |
| kp/xsp/alpha/MAGNETO_BOTH			 | Alpha MAGNETO BOTH | |
| kp/xsp/alpha/MAGNETO_START		 | Alpha MAGNETO START	 | |
| kp/xsp/alpha/white_left			 | Alpha WHITE Left		 | |
| kp/xsp/alpha/white_right			 | Alpha WHIRE Right	 | |
| kp/xsp/alpha/AP_DISC				 | Alpha Autopilot Disc	 | |
| kp/xsp/alpha/PTT					 | Alpha PTT			 | |
| kp/xsp/alpha/LEFT_ROCK_forward	 | Alpha Left Rocker forward	| |
| kp/xsp/alpha/LEFT_ROCK_backward	 | Alpha Left Rocker backward	| |
| kp/xsp/alpha/RIGHT_ROCK_forward	 | Alpha Right Rocker forward	| |
| kp/xsp/alpha/RIGHT_ROCK_backward	 | Alpha Right Rocker backward	| |
| kp/xsp/alpha/UPPER_ROCK_left		 | Alpha Upper Rocker Left		| |
| kp/xsp/alpha/UPPER_ROCK_right		 | Alpha Upper Rocker Right		| |
| kp/xsp/alpha/LOWER_ROCK_left		 | Alpha Lower Rocker Left		| |
| kp/xsp/alpha/LOWER_ROCK_right		 | Alpha Lower Rocker Right		| |
| Honeycomb Bravo Throttle | | |
| kp/xsp/bravo/mode_alt		 | Bravo AP Mode ALT		 | mode rotary ALT-VS-HDG-CRS-IAS |
| kp/xsp/bravo/mode_vs		 | Bravo AP Mode VS			 | |
| kp/xsp/bravo/mode_hdg		 | Bravo AP Mode HDG		 | |
| kp/xsp/bravo/mode_crs		 | Bravo AP Mode CRS		 | |
| kp/xsp/bravo/mode_ias		 | Bravo AP Mode IAS		 | |
| kp/xsp/bravo/knob_up		 | Bravo AP Knob Up			 | DECR-INCR Rotary |
| kp/xsp/bravo/knob_dn		 | Bravo AP Knob Down		 | |
| kp/xsp/bravo/button_hdg	 | Bravo HDG Button			 | AP MODE switches |
| kp/xsp/bravo/button_nav	 | Bravo NAV Button			 | |
| kp/xsp/bravo/button_apr	 | Bravo APR Button			 | |
| kp/xsp/bravo/button_rev	 | Bravo REV Button			 | |
| kp/xsp/bravo/button_alt	 | Bravo ALT Button			 | |
| kp/xsp/bravo/button_vsp	 | Bravo VSP Button			 | |
| kp/xsp/bravo/button_ias	 | Bravo IAS Button			 | |
| kp/xsp/bravo/button_ap"	 | Bravo Autopilot Button	 | larger AUTO PILOT switch |
| kp/xsp/bravo/toga_press	 | Bravo Press Left TOGA	 | |
| kp/xsp/bravo/switch1_on	 | Bravo Switch 1 On		 | prepare for other switches not functioning yet |
| kp/xsp/bravo/switch2_on	 | Bravo Switch 2 On		 | |
| kp/xsp/bravo/switch3_on	 | Bravo Switch 3 On		 | |
| kp/xsp/bravo/switch4_on	 | Bravo Switch 4 On		 | |
| kp/xsp/bravo/switch5_on	 | Bravo Switch 5 On		 | |
| kp/xsp/bravo/switch6_on	 | Bravo Switch 6 On		 | |
| kp/xsp/bravo/switch7_on	 | Bravo Switch 7 On		 | |
| kp/xsp/bravo/switch1_off	 | Bravo Switch 1 Off		 | |
| kp/xsp/bravo/switch2_off	 | Bravo Switch 2 Off		 | |
| kp/xsp/bravo/switch3_off	 | Bravo Switch 3 Off		 | |
| kp/xsp/bravo/switch4_off	 | Bravo Switch 4 Off		 | |
| kp/xsp/bravo/switch5_off	 | Bravo Switch 5 Off		 | |
| kp/xsp/bravo/switch6_off	 | Bravo Switch 6 Off		 | |
| kp/xsp/bravo/switch7_off	 | Bravo Switch 7 Off		 | |

Each aircraft module implements a function that will light the annunciators and other lights on the Bravo Throttle unit. The exact assignments of the lights depends on the respective aircraft addon.

To use this functionality use the Honeycomb Configurator for X-Plane 11 and load the two profiles provided under the Aircraft folder. You also need to add the Honeycomb AFC plugin in XP...\Resources\plugins folder. Also create a new joystick profile for the aircraft addon which only assigns axes to the Alpha or Bravo.