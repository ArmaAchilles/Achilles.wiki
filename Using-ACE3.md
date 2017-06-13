### Contents:
1. [Notes](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Using-ACE3#notes)
2. [Advanced Weather Change Module](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Using-ACE3#advanced-weather-change-modul)
3. [Features enabled by ACE3](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Using-ACE3#features-enabled-by-ace3)

### Notes:
Everything related to [ACE3](https://steamcommunity.com/sharedfiles/filedetails/?id=463939057) in combination with Achilles.

### Advanced Weather Change Module:
The "Advanced Weather Change" module does not work properly with ACE3 by default.<br>
In order to get it working, you have to disable at least all sync parameters of the ACE weather system.<br>
This is done by placing a "Weather" module (category "ACE") in your mission in Eden editor.<br>
In the example below all paramters were disabled (at least "Sync rain", "Sync wind" and "Sync misc" have to be):<br><br>
![](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.6)/Pictures/wiki_ace_weather.png)<br><br>

### Features enabled by ACE3:
Feature|Notes
---|---
Fast-Roping | Does only work if ACE3 or [Advanced Rappelling (AR)](http://steamcommunity.com/sharedfiles/filedetails/?id=713709341) is present.<br> Note that AR is recommended, since the ACE3 fast-roping does not work properly for AI in MP.<br> If both add-ons are present, AR fast-roping will be used.
Modules in category "ACE medical" | Modules in this category also work in vanilla, but their effects change when ACE3 is present.
ACE 3 Defusing for IEDs | If Can be Disarmed is selected when creating an IED, then a ACE 3 defusal kit is required to defuse the IED.
