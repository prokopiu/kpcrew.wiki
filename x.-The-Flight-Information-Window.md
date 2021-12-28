## Overview

The window is opened by pressing on the [@] button in the control window or by executing the XP11 command.
![Basic Flight Information Window](https://github.com/prokopiu/kpcrew/blob/main/documentation/images/basicinfowindow.PNG)

Button **[SET AIRCRAFT COLD & DARK]** will show the procedure to put the aircraft into the cold and dark mode in the control window. Use the Master button [M] to start the procedure.

Button **[SET AIRCRAFT TURNAROUND]** will show the procedure to put the aircraft into the turnaround mode in the control window. Use the Master button [M] to start the procedure.

The information area shows information about the aircraft, the position, weights, times and a selfmade local METAR string (built from the current XP11 weather data).

Below are the various sections to configure the flight or KPCrew. You can open and close each section.

Finally you can save the current state of all fields above in its own config file (name is in the name field). This allows to save and load any pre-existing configuration. You can find these files in the FlyWithLua modules folder.

## Configuring KPCrew

![Basic Flight Information Window](https://github.com/prokopiu/kpcrew/blob/main/documentation/images/configuration.PNG)

 - **A/P Initial Heading**: will set the heading of the autopilot initially on startup
 - **A/P Initial Speed**: will set the speed selector initially on startup
 - **A/P Initial Altitude**: will set the altitude of the autopilot initially on startup
 - **Default Transition**: The default transition altitude to be set initially. Use 5000 for Germany, 18000 for US etc...
 - **Barometer Setting**: Switch aircraft altimeters to inHG or HPa depending on where you fly
 - **Initial Power-Up**: Turn on Power depending on this setting - GPU initially and later APU or APU from the start
 - **Minimums**: Switch the minimums/DH/DA of the aircraft to RADIO (Decision Height) or BARO (Decision Altiude)
 - **Weight Units**: Display all weights in KG or LBS depending on this setting
 - **Eays use**: EASY lets the virtual copilot do all the settings for you in the checklists, MANUAL has you perform the steps.

## Setting Flight Parameters

![Flight Information](https://github.com/prokopiu/kpcrew/blob/main/documentation/images/FlightInformation.PNG)

 - **Callsign**: Callsign for this flight
 - **Origin**: ICAO code of departure airport
 - **Destination**: ICAO code of arrival airport
 - **Cruise Altitude FL**: Cruise flight level
 - **T/O Fuel**: Fuel to be loaded (no units) - only information at this time
 - **[P] OFF BLOCK**: Off block time, press [P] to set to current time (will be set automatically during flight) from pushback
 - **[O] ON BLOCK**: On block time, press [O] to set to current time (will be set automatically during flight)
 - **[T] TAKEOFF**: Takeoff time, press [T] to set to current time (will be set automatically during flight)
 - **[L] LANDED**: Landing time, press [L] to set to current time (will be set automatically during flight)
 - **[ET START/STOP] ELAPSED**: Elapsed time, use button to start/stop the counter, [ET RESET] to set to 00:00
 - **[NEW FLIGHT]**: Clear all flight related fields and reset before starting a new flight

