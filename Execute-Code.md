###Note:
This page is dedicated to the "Execute Code" module.

###Restricting the module:
The "Execute Code" module is very powerful for a Zeus with knowledge of scripting. With great power there also comes responsibility.<br>
If you do not want to enable the module for anyone, you can block the module with the code below (local execution):

>[missionNamespace](https://community.bistudio.com/wiki/missionNamespace) [setVariable](https://community.bistudio.com/wiki/setVariable) ['Ares_Allow_Zeus_To_Execute_Code', false, true];

You can either execute that line with the “Execute Code” module yourself or by adding the line below in your [init.sqf](https://community.bistudio.com/wiki/Event_Scripts) in the mission folder:

>If (local player) then {[missionNamespace](https://community.bistudio.com/wiki/missionNamespace) [setVariable](https://community.bistudio.com/wiki/setVariable) ['Ares_Allow_Zeus_To_Execute_Code', false]};

Note that the module will be still available for admins.

###Build-in script arguments:
There are two arguments available for your script:
- &#95;this select 0&nbsp;&nbsp;&nbsp;&nbsp;ARRAY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xyz position where the module was placed.
- &#95;this select 1&nbsp;&nbsp;&nbsp;&nbsp;_OBJECT_&nbsp;&nbsp;&nbsp;&nbsp;Returns the object on which the module was placed. Returns [ObjNull](https://community.bistudio.com/wiki/objNull) if the module was not placed on an object.