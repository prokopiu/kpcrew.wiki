## How does it Work?

### Startup
Once you have installed the lua files in the correct places, next time your X-Plane starts it will also automatically start KPCrew. If you have loaded one of the supported aircraft add-ons (currently the Zibo Mod B738) you will see the control window showing on the bottom of the XP11 screen. By default it is a floating window you can move and even bring out onto another screen.

![Control Window](https://github.com/prokopiu/kpcrew/blob/main/documentation/images/controlwindow.png)

### The Control Window

These are the elements of the Control Window:

 - **[M]**: Master button; the most used button in KPCrew, start procedures and move through the steps with a click
 - **[Left instructions & checklist item display]**: Shows the current step/instruction. Blinks when interactive item
 - **[P]**: Pause button; pauses the execution of a procedure or checklist
 - **[S]**: Stop button; Cancels the execution of procedure or checklist
 - **[<]**: Previous button; Allows you to move through the available procedures/checklists, in this case backward
 - **[>]**: Next button; Allows you to move through the available procedures/checklists, in this case forward
 - **[Current procedure/checklist]**: Shows the current checklist or procedure to be executed or just executing
 - **[@]**: Flight Information/Configuration Window; Open the window to enter data, read briefings and configure KPCrew
 - **[L]**: Procedure List Item window: Debug window to see content of procedures while they are being executed
	
### X-Plane Commands

You can assign commands to buttons or keys for most of the above items:

 - **kp/crew/master_button** = KPCrew Master Button
 - **kp/crew/secondary_button** = KPCrew Secondary Button
 - **kp/crew/next_button** = KPCrew Next Button
 - **kp/crew/previous_button** = KPCrew Previous Button
 - **kp/crew/info_window** = KPCrew Information Window
	
### FlyWithLua Macros

You can also perform certain actions from the FlyWithLua Macro section:

![FlyWithLua Macros](https://github.com/prokopiu/kpcrew/blob/main/documentation/images/flywithluamacros.PNG)

 - **KPCrew Re-Start** starts the whole script again
 - **KPCrew Open Master Window** Opens the Control Window
 - **KPCrew Open Flight Info** opens the Flight information/configuration window

### Selecting and Starting Procedures/Checklists 

The procedures do come in the sequence they are supposed to be executed during the flight. Some of them can be optional and you can skip them (depends on aircraft type). You can also choose to only run the checklist and jump over the associated procedures.

To skip a procedure or checklist use the **\[>\]** button. Skipping procedures means that certain settings  have not been made and you may have to do them yourself. 

To start a procedure/checklist use the **\[M\]** button (or the command associated to a key/joystick button).

Sample sequence of procedures/checklists for the Zibo Mod B738:

 1. PRELIMINARY PREFLIGHT PROCEDURE
 2. FLIGHT PREPARATIONS
 3. PREFLIGHT PROCEDURE
 4. PREFLIGHT CHECKLIST (PM)
 5. FLIGHT BRIEFINGS
 6. BEFORE START PROCEDURE
 7. BEFORE START CHECKLIST (F/O)
 8. STARTUP AND PUSHBACK
 9. BEFORE TAXI CHECKLIST (F/O)
 10. BEFORE TAKEOFF CHECKLIST (F/O)
 11. ENTERING RUNWAY PROCEDURE
 12. TAKEOFF & CLIMB
 13. AFTER TAKEOFF CHECKLIST (PM)
 14. APPROACH BRIEFING
 15. DESCEND CHECKLIST (PM)
 16. APPROACH CHECKLIST (PM)
 17. LANDING
 18. LANDING CHECKLIST (PM)
 19. FINAL
 20. CLEANUP
 21. SHUTDOWN
 22. SHUTDOWN CHECKLIST (F/O)
 23. SECURE AIRCRAFT
 24. SECURE AIRCRAFT CHECKLIST (F/O)
 25. TURN AROUND STATE
 26. COLD & DARK
 
 See also [Zibo Mod B738 Flows](../aircraft/KPCrew%20v2.2%20B738%20Flows.pdf)