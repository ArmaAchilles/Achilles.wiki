###Content:
1. [Note](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#note)
2. [Register Custom Module](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#register-custom-module)
3. [Integrate Selection Option](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#integrate-selection-option)
4. [Dynamic Dialogs](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#dynamic-dialogs) 

###Note:
This page is dedicated to the "Execute Code" module. This module allows you executing scripts and thus, also implementing [[Custom Modules]].

###Register Custom Module:
As in Ares you can define your own custom modules. The function to register custom modules is [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf).<br>
There are two wais to use that function:<br>

1) You can define a custom module in the mission. As an example you can place the code below in [init.sqf](https://community.bistudio.com/wiki/Event_Scripts) of your mission:

> if (local player and (isClass (configFile >> "CfgPatches" >> "achilles_modules_f_achilles"))) then<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["My Category", "My Module",<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_module_position = param [0,[0,0,0],&#91;&#91;&#93;&#93;];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_object = param [1,ObjNull,[ObjNull]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;systemChat format ["Module position: %1", _module_position];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;systemChat format ["Selected Object: %1", _selected_object ]<br>
> &nbsp;&nbsp;&nbsp;&nbsp;}] call [Ares_fnc_RegisterCustomModule](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf);<br>
> };<br>

2) Execute [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf) with the [[Execute Code]] module.

###Integrate Selection Option:
A template to integrate the [Selection Option] is presented below:
> ["My Category", "My Module",<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp; private "_selected_objects";
> &nbsp;&nbsp;&nbsp;&nbsp; _module_position = param [0,[0,0,0],&#91;&#91;&#93;&#93;];<br>
> &nbsp;&nbsp;&nbsp;&nbsp; _selected_object = param [1,ObjNull,[ObjNull]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp; <br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (isNull _selected_object) then<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_objects = ["objects"] call [Achilles_fnc_SelectUnits](https://github.com/oOKexOo/AresModAchillesExpansion/blob/master/%40AresModAchillesExpansion/addons/ui_f/functions/common/fn_SelectUnits.sqf);<br>
> &nbsp;&nbsp;&nbsp;&nbsp;} else<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_objects = [_selected_object];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (isNil "_selected_objects") exitWith {};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (count _selected_objects == 0) exitWith <br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;["No object was selected!"] call [Ares_fnc_ShowZeusMessage](https://github.com/oOKexOo/AresModAchillesExpansion/blob/master/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_ShowZeusMessage.sqf);<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;playSound "FD_Start_F"<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;systemChat str [_module_position, _selected_objects];<br>
> }] call [Ares_fnc_RegisterCustomModule](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf);

As you see in the line with [systemChat](https://community.bistudio.com/wiki/systemChat), there are two private variables available:
- &#95;module_position&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns [position AGLS](https://community.bistudio.com/wiki/Position#PositionAGLS) where the module was placed.
- &#95;selected_object&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Array of selected [objects](https://community.bistudio.com/wiki/Object).

###Dynamic Dialogs: