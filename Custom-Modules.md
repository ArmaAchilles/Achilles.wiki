###Content:
1. [Note](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#note)
2. [Restricting the module](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#restricting-the-module)
3. [Build-in script arguments](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#build-in-script-arguments)
4. [Global Variables](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#build-in-script-arguments) 
5. [Locality](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#locality)

###Note:
This page is dedicated to the "Execute Code" module. This module allows you executing scripts and thus, also implementing [[Custom Modules]].

###Register Custom Module:
As in Ares you can define your own custom modules. The function to register custom modules is [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf).<br>
There are two wais to use that function:<br>

1) You can define a custom module in the mission. As an example you can place the code below in [init.sqf](https://community.bistudio.com/wiki/Event_Scripts) of your mission:

> if (local player and (isClass (configFile >> "CfgPatches" >> "achilles_modules_f_achilles"))) then<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;// Ares is loaded, register the custom module.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["My Category", "My Module",<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_module_position = param [0,[0,0,0],[[]]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_object = param [1,ObjNull,[ObjNull]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;systemChat fromat ["Module position: %1\nSelected Object: %2", _module_position, _selected_object ]<br>
> &nbsp;&nbsp;&nbsp;&nbsp;}] call Ares_fnc_RegisterCustomModule;<br>
> };<br>

2) Execute [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf) with the [[Execute Code]] module.

###Baisc Dialogs:

###Advanced Dialogs: