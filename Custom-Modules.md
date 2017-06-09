### Contents:
1. [Notes](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#notes)
2. [Register Custom Modules](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#register-custom-modules)
3. [Integrate Selection Option](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#integrate-selection-option)
4. [Dynamic Dialogs](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Custom-Modules#dynamic-dialogs) 

### Notes:
This page is dedicated to how to register custom modules. You can furthermore find here some useful functions for your module script.

### Register Custom Modules:
As in Ares you can define your own custom modules. The function to register custom modules is [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf).<br>
The function takes three arguments:
- &#95;this select 0&nbsp;&nbsp;&nbsp;&nbsp;_STRING_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Module Category Name (If the category already exists, the modul will be appended to that category)
- &#95;this select 1&nbsp;&nbsp;&nbsp;&nbsp;_STRING_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Module Name (If the module already exists, the old module gets overridden).
- &#95;this select 2&nbsp;&nbsp;&nbsp;&nbsp;_CODE_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Code that is executed when the module is placed.<br>

There are two arguments available for your code:
- &#95;this select 0&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns [position AGLS](https://community.bistudio.com/wiki/Position#PositionAGLS) where the module was placed.
- &#95;this select 1&nbsp;&nbsp;&nbsp;&nbsp;_OBJECT_&nbsp;&nbsp;&nbsp;&nbsp;Returns [ObjNull](https://community.bistudio.com/wiki/objNull) or the [object](https://community.bistudio.com/wiki/Object) on which the module was placed.<br>

There are two ways to integrate [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf):<br>

1) You can define a custom module in the mission. As an example you can place the code below in the [initPlayerLocal.sqf](https://community.bistudio.com/wiki/Event_Scripts) of your mission:

> if (not isNull getAssignedCuratorLogic player and {isClass (configFile >> "CfgPatches" >> "achilles_modules_f_achilles")}) then<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;// Note that the line below has to be uncommented if your mission is a Zeus Game Master mission.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;// waitUntil {missionnamespace getvariable ["BIS_moduleMPTypeGameMaster_init", false] and {not isNil "ares_category_list"}};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["My Category", "My Module",<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_module_position = param [0,[0,0,0],&#91;&#91;&#93;&#93;];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_object = param [1,ObjNull,[ObjNull]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;systemChat format ["Module position: %1", _module_position];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;systemChat format ["Selected Object: %1", _selected_object ]<br>
> &nbsp;&nbsp;&nbsp;&nbsp;}] call [Ares_fnc_RegisterCustomModule](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf);<br>
> };<br>

2) Execute [`Ares_fnc_RegisterCustomModule`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf) with the [[Execute Code]] module.

### Integrate Selection Option:
A template to integrate the [Selection Option](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Selection-Option) is presented below:
> ["My Category", "My Module",<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp; private _module_position = param [0,[0,0,0],&#91;&#91;&#93;&#93;];<br>
> &nbsp;&nbsp;&nbsp;&nbsp; private _selected_object = param [1,ObjNull,[ObjNull]];<br>
> &nbsp;&nbsp;&nbsp;&nbsp; <br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (isNull _selected_object) then<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_objects = ["objects"] call [Achilles_fnc_SelectUnits](https://github.com/oOKexOo/AresModAchillesExpansion/blob/master/%40AresModAchillesExpansion/addons/ui_f/functions/common/fn_SelectUnits.sqf);<br>
> &nbsp;&nbsp;&nbsp;&nbsp;} else<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_selected_objects = [_selected_object];<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;// if selection option was cancled<br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (isNil "_selected_objects") exitWith {};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;// if selection is empty<br>
> &nbsp;&nbsp;&nbsp;&nbsp;if (count _selected_objects == 0) exitWith<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;["No object was selected!"] call [Ares_fnc_ShowZeusMessage](https://github.com/oOKexOo/AresModAchillesExpansion/blob/master/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_ShowZeusMessage.sqf);<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;playSound "FD_Start_F"<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;systemChat str [_module_position, _selected_objects];<br>
> }] call [Ares_fnc_RegisterCustomModule](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/functions_f_ares/common/fn_RegisterCustomModule.sqf);

As you see in the line with [systemChat](https://community.bistudio.com/wiki/systemChat), there are two private variables available:
- &#95;module_position&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns [position AGLS](https://community.bistudio.com/wiki/Position#PositionAGLS) where the module was placed.
- &#95;selected_object&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Array of selected [objects](https://community.bistudio.com/wiki/Object).

### Dynamic Dialogs:
A good module needs a GUI. For this purpose Ares provides a dynamic dialog which is extended in Achilles.<br>
The function to create dynamic dialogs is [`Ares_fnc_ShowChooseDialog`](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/%40AresModAchillesExpansion/addons/ui_f/functions/dynamic/fn_ShowChooseDialog.sqf).<br>
The function takes two to three arguments:
- &#95;this select 0&nbsp;&nbsp;&nbsp;&nbsp;_STRING_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dialog Title (will be displayed in the header)
- &#95;this select 1&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Array of arrays (see below)
- &#95;this select 2&nbsp;&nbsp;&nbsp;&nbsp;_STRING_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(optional) Name of a custom function that gets executed when the dialog is opened, closed and when the value of a combo box was changed.<br>

The array of arrays can have different structures. One array corresponds to one GUI choice element. Note that the structure determines the type of the control.

Control Type | _this select _i | Data Type | Description
--- | --- | --- | ---
All Types | _i = 0 | _STRING_ | Label of the choice
Combo Box | _i = 1 | _ARRAY_ | Array of strings corresponding to the different choices
&nbsp; | _i = 2 | _SCALAR_ | (optional) Default choice (index given by array of choices starting with 0
Text | _i = 1 | _STRING_ | Has to be an empty string "" (one-liner) or "MESSAGE" (larger box; since 0.0.6)
&nbsp; | _i = 2 | _STRING_ | (optional) Default string in the text window.
Slider | _i = 1 | _STRING_ | String has to be "SLIDER"
&nbsp; | _i = 2 | _SCALAR_ | (optional) Default slider value (between 0 and 1).
Sides | _i = 1 | _STRING_ | String has to be "ALLSIDE" (include [sideLogic](https://community.bistudio.com/wiki/sideLogic)) or "SIDE" (excludes [sideLogic](https://community.bistudio.com/wiki/sideLogic))
&nbsp; | _i = 2 | _SCALAR_ | (optional) Default side (0 => sideLogic; 1 => east; 2 => west; 3 => independent; 4 => civilian)
All Types | _i = 3 | _BOOLEAN_ | (optional) force to always use default value given in _i = 2 (false by default)<br>

The function returns an array which contains all the choices in the order the GUI choice elements were given.
The data type of the array element depends on the control type:<br>

Control Type | Data Type | Description
--- | --- | ---
Combo Box | _SCALAR_ | Choice index (index given by array of choices starting with 0).
Text | _STRING_ | Returns the text.
Slider | _SCALAR_ | Returns the slider value (between 0 and 1).
*Sides | _SCALAR_ | Value mapping: 0 => sideLogic; 1 => east; 2 => west; 3 => independent; 4 => civilian. The values correspond to "side ID" + 1 (except for sideLogic); also see [BIS_fnc_sideType](https://community.bistudio.com/wiki/BIS_fnc_sideType) and [BIS_fnc_sideName](https://community.bistudio.com/wiki/BIS_fnc_sideName).

*Note that currently only a single "sides" control is supported per dialog. 

Here is an example of a dialog that integrates several available control types:
> _dialog_result = ["Test Dialog",<br>
> [<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["Combo Box Control", ["Choice 1","Choice 2"], 1],<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["Text Control", "", "default text"],<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["Slider Control", "SLIDER", 1],<br>
> &nbsp;&nbsp;&nbsp;&nbsp;["Side Control", "SIDE", 2]<br>
> ]] call [Ares_fnc_showChooseDialog](https://github.com/oOKexOo/AresModAchillesExpansion/blob/master/%40AresModAchillesExpansion/addons/ui_f/functions/dynamic/fn_ShowChooseDialog.sqf);<br>
> if (count _dialog_result == 0) exitWith {};<br>
> <br>
> systemChat format ["Combo Box Result: %1", _dialog_result select 0];<br>
> systemChat format ["Typed Text: %1", _dialog_result select 1];<br>
> systemChat format ["Slider Result: %1", _dialog_result select 2];<br>
> systemChat format ["Selected Side: %1", _dialog_result select 3];

Note that if the dialog is cancled, the function returns an empty array. In order to catch that case, the following line was introduced:<br>
> if (count _dialog_result == 0) exitWith {};

<br>You should get the same result as below:<br><br>
![](https://github.com/oOKexOo/AresModAchillesExpansion/blob/(0.0.5)/wiki_dynamic_dialog.png?raw=true)