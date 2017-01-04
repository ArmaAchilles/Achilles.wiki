###Note:
- You can add custom music in your mission which are available in the "Music" module since Achilles V.0.0.1.<br>
In order to get it working properly, you have to define the "name", "duration" and "musicClass" attributes in your custom music class.<br>
- More information about custom music in missions is available in the [BIKI](https://community.bistudio.com/wiki/Description.ext#CfgMusic).<br>

###Example:
> class CfgMusic<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;tracks[]={};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;class ArmA2_Reforger<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// Display Name<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name = "ArmA2 Reforger";<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// Given in seconds; Is converted in mm:ss and shown in Zeus interface.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration = 155;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// Definition needed in order to unlock the music (can be "Lead", "Action", "Stealth", "Calm".<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;musicClass = "Lead";<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sound[] = {"music\Ambient08_Reforger.ogg", db+10, 1.0};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> };
