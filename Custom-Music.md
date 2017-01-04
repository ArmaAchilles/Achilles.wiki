###Note:
- You can add custom music in your mission which are available in the "Music" module since Achilles V.0.0.1.
In order to get it working properly, you have to define the "name", "duration" and "musicClass" attributes in your custom music class.
- More information about custom music in missions is available in the [BIKI](https://community.bistudio.com/wiki/Description.ext#CfgMusic).

***
<PRE>
class CfgMusic
{
	tracks[]={};
	class ArmA2_Reforger
	{
		name = "ArmA2 Reforger";	// Display Name
		duration = 155; 			// Given in seconds; Is converted in mm:ss and shown in Zeus interface.
		musicClass = "Lead"; 		<span style="color: green">// Definition needed in order to unlock the music (can be "Lead", "Action", "Stealth", "Calm".
		sound[] = {"music\Ambient08_Reforger.ogg", db+10, 1.0};
	};
};
</PRE>
***

