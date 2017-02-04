###Content:
1. [Note](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#note)
2. [Restricting the module](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#restricting-the-module)
3. [Build-in script arguments](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#build-in-script-arguments)
4. [Global Variables](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#build-in-script-arguments) 
5. [Locality](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/Execute-Code#locality)

###Note:
This page is dedicated to the "Execute Code" module. This module allows you executing scripts and thus, also implementing [[Custom Modules]].

###Restricting the module:
The "Execute Code" module is very powerful for a Zeus with knowledge of scripting. With great power there also comes responsibility.<br>
If you do not want to enable the module for anyone, you can block the module with the code below (local execution):

>[missionNamespace](https://community.bistudio.com/wiki/missionNamespace) [setVariable](https://community.bistudio.com/wiki/setVariable) ['Ares_Allow_Zeus_To_Execute_Code', false, true];

You can either execute that line with the “Execute Code” module yourself or by adding the line below in your [init.sqf](https://community.bistudio.com/wiki/Event_Scripts) in the mission folder:

>If (local player) then<br>
>{<br>
>&nbsp;&nbsp;&nbsp;&nbsp;[missionNamespace](https://community.bistudio.com/wiki/missionNamespace) [setVariable](https://community.bistudio.com/wiki/setVariable) ['Ares_Allow_Zeus_To_Execute_Code', false];<br>
>};<br>

Note that the module will still be available for admins (since V.0.0.5).

###Build-in script arguments:
There are two arguments available for your script:
- &#95;this select 0&nbsp;&nbsp;&nbsp;&nbsp;_ARRAY_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns [position AGLS](https://community.bistudio.com/wiki/Position#PositionAGLS) where the module was placed.
- &#95;this select 1&nbsp;&nbsp;&nbsp;&nbsp;_OBJECT_&nbsp;&nbsp;&nbsp;&nbsp;Returns [ObjNull](https://community.bistudio.com/wiki/objNull) or the [object](https://community.bistudio.com/wiki/Object) on which the module was placed.

###Global Variables:
You can assign a global variable to an object with the "Bind Variable to Object" module.<br>
These variables are then available in the "Execute Code" module.

###Locality:
The "mode" combo box allows specifying for which machines your script shall be executed:
- **local**: only executes the code on your machine.
- **server**: only executes the code on the server.
- **global**: Executes the code on all machines (clients & server).
- **global & JIP**: Executes the code on all machines (clients & server) and in addition for [JIPs](https://community.bistudio.com/wiki/Join_In_Progress) (since V.0.0.5).

Note that the module logic (icon on map) does not disappear if you include JIP. In the case you delete the module logic, your script will be removed from the JIP queue and thus it will no longer be executed for future JIPs.