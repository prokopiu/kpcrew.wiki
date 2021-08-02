## Startup
Once you have installed the lua files in the correct places, next time your X-Plane starts will also automatically start KPCrew provided you have loaded a supported aircraft (e.g. the Zibo B738).

You will see the main window which can be pushed around inside the X-Plane window or externalized onto a separate screen (as with many other plugin windows).

![main_window](https://github.com/prokopiu/kpcrew/blob/main/documentation/main_window.png)

If you have Xchecklist installed and used my clist.txt it will also open the 1st page of the checklist. I personally keep the “Auto Hide” option on so that the checklist disappears again when it is finished. KPCrew will call it up when needed.

![xchecklistsetting](https://github.com/prokopiu/kpcrew/blob/main/documentation/xchecklistsetting.PNG)

## The Main Window
![layoutmainwindow](https://github.com/prokopiu/kpcrew/blob/main/documentation/layoutmainwindow.PNG)
This window will show up whenever you start FlyWithLua and the Lua scripts reload. Should it be closed by you can call it up again by using a FlyWithLua macro or a command that you assign to a button or key:

![layoutwindows](https://github.com/prokopiu/kpcrew/blob/main/documentation/xp11menus.png)

You can also restart KPCrew from scratch by using the **KPCrew Re-Start** macro. All the macros are also available as commands for programming. To reopen the main window use **KPCrew Window Open**.

![commands](https://github.com/prokopiu/kpcrew/blob/main/documentation/xp11commands.PNG)

This is what the commands/macros do:
* **KPCrew Information Window/Flight Info Open/@**: Opens the information window.
* **KPCrew Master Button/M**: Master button, starts procedures and progresses through the steps.
* **KPCrew Next Button/>**: Selects the next procedure
* **KPCrew Previous Button/<**: Selects the previous procedure
* **KPCrew Secondary Button/S**: At the moment only stops a running procedure
* **KPCrew Departure Window/Departure Briefing**: Opens the form for departure information
* **KPCrew Approach Window/Approach Briefing**: Opens the form for arrival information

## The Master Button (M)
This button is what you will use most. You should program yourself a convenient button or key in X-Plane as you will press the master button for every interactive step and also to start a procedure.

A procedure shown in the let display can be started with the master button like 1 COLD & DARK – OPTIONAL as shown in this sample:

![main_window](https://github.com/prokopiu/kpcrew/blob/main/documentation/main_window.png)

Once started it will run through automatically unless a user interaction is required. In the following screenshot you will be asked to confirm that you have done the CDU Preflight (programmed the FMS/FMC/FMGS). The procedure will wait until you confirm with the Master button.


... TBC