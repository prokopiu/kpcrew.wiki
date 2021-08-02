# KPCrew v2 Virtual FO (X-Plane 11, FlyWithLua)
Version 2.1.0.1, 07.2021
![titelimage](https://github.com/prokopiu/kpcrew/blob/main/documentation/titleimage.png)
## Introduction
Coming from the FSX/P3D world I know the FS2Crew products which I had for all payware aircraft if available. I always wished that I could get something like that for X-Plane. FlyWithLua turned out to be a great programming environment for X-Plane and I decided to try replicating something like FS2Crew for the Zibo B738. Why the Zibo? Because it is the most accessible and function-rich freeware aircraft in X-Plane and I love the Boeing 737s.

What does it do? Basically you have a helping hand, a virtual first officer which is able to run procedures on your command. These procedures are as close as I can have them to real procedures, partially I get inspiration from FS2Crew (a great tool I would always recommend).

There are other tools out there which do similar things, the most versatile one being XFirstOfficer. I had a KPCrew version with XFirstOfficer but it turned out a lot of work and although quite versatile, restricted me at some locations due to the way the steps are defined. Still XFirstOfficer is great and I can recommend it to people who want to quickly bring together small procedures without programming.

Having said that, KPCrew is one big programming exercise and I can understand that it will be difficult for people without experience in Lua programming to change or extend things. If you want to do that then look at other tools as mentioned above.

Will there be other aircraft? Yes, now it also contains the FJS B737-200 and I plan to have KPCrew support for the IXEG 733 and even the JarDesign A330. Eventually, when I have time for it (the famous words…) I will attempt to cover all my aircraft :-) (Maybe you should not hold your breath here….)

KPCrew went through several iterations, initially I called it Zibocrew. The initial concept was clunky and inflexible. I think I now have a good enough concept to easily extend the scripts. I even have now background events. As it is with Lua, you can see all that I did but when you change code you are on your own – I will not have the time to support this or hold hands with the installation. This is one of the reasons why I hesitate to release this publicly.

I am also working on a way to make the checklists more intelligent. At the moment, using the Easy mode will set all checklist items correctly and tick the box for you. In the future and when using manual mode, the checklist will pause at certain steps until you have corrected the item.

[Installation](https://github.com/prokopiu/kpcrew/wiki/Installation)