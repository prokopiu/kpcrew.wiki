# KPCrew 2.2 alpha5 (02 2022)
FlyWithLua scripts to simulate a virtual first officer in X-Plane 11. THIS IS A COMPLETE REWRITE AND STILL IN ALPHA. PLEASE REMOVE ANY OLDER KPCREW FILES FROM SCRIPTS AND MODULES FOLDER!

## Introduction
Coming from the FSX/P3D world I know the FS2Crew products which I had for all payware aircraft if available. I always wished that I could get something like that for X-Plane. FlyWithLua turned out to be a great programming environment for X-Plane and I decided to try replicating something like FS2Crew for the Zibo B738. 

Why the Zibo? Because it is the most accessible and function-rich freeware aircraft in X-Plane and I love the Boeing 737s.

### New Developments
Step by step I am rewriting the tool from the ground up. I try to do this so that you can still use the tool as it is now but changed or new features will be added on by one.

* Take out the hardware related functionality in a separate tool/script called kphardware. Allows you to decide if you want to use my commands and datarefs to integrate with the likes of Honeycomb or GoFlight or Saitek. Standardized profiles allow you to switch supported aircraft and have the hardware work without changing things all the time. I will add profiles for most aircraft one by one. There is also a default profile which works with Laminar jets and turboprops (although not everything is supported). **Available since 2.2-alpha5**

* Completely rewrite the way I interface with the aircraft addon. Split up in systems and have standardized functions (actuate(), getStatus()) so that it can easily be used in datarefs and commands. No more complicated table hierarchies. With every release I will extend those systems for use with kpcrew (base versions works with kphardware) **Started in 2.2-alpha5**

* Completely different way to do the checklist and procedure display. I will integrate it with kpcrew 2.2 functionality so that you still have the old flows but new displays for the checklist. 

* Complete rewrite of preferences and flight phase UIs in line with the object model I do for everything now.

### What does it do? 

Basically you have a helping hand, a virtual first officer which is able to run procedures on your command. These procedures are as close as I can have them to real procedures, partially I get inspiration from FS2Crew (a great tool I would always recommend).

There are other tools out there which do similar things, the most versatile one being XFirstOfficer. I had a KPCrew version with XFirstOfficer but it turned out a lot of work and although quite versatile, restricted me at some locations due to the way the steps are defined. Still XFirstOfficer is great and I can recommend it to people who want to quickly bring together small procedures without programming.

Having said that, KPCrew is one big programming exercise and I can understand that it will be difficult for people without experience in Lua programming to change or extend things. If you want to do that then look at other tools as mentioned above.

### Other Aircraft Supported?

Will there be other aircraft? Yes, it will also contain the FJS B737-200 and many other planes if I have the addon and find the time to research it.

### History of KPCrew
KPCrew went through several iterations, initially I called it Zibocrew. The initial concept was clunky and inflexible. I think I now have a good enough concept to easily extend the scripts. I even have now background events. As it is with Lua, you can see all that I did but when you change code you are on your own – I will not have the time to support this or hold hands with the installation. This is one of the reasons why I hesitated to release this publicly.

