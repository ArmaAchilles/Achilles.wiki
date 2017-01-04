###Note:
- You can add custom music in your mission which are available in the "Music" module since Achilles V.0.0.1.<br>
In order to get it working properly, you have to define the "name", "duration" and "musicClass" attributes in your custom music class.<br>
- More information about custom music in missions is available in the [BIKI](https://community.bistudio.com/wiki/Description.ext#CfgMusic).<br>

###Example:
> class&nbsp;CfgMusic<br>
> {<br>
> &nbsp;&nbsp;&nbsp;&nbsp;tracks[]={};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;class&nbsp;ArmA2_Reforger<br>
> &nbsp;&nbsp;&nbsp;&nbsp;{<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name&nbsp;=&nbsp;"ArmA2&nbsp;Reforger";&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;Display&nbsp;Name<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration&nbsp;=&nbsp;155;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;Given&nbsp;in&nbsp;seconds;&nbsp;Is&nbsp;converted&nbsp;in&nbsp;mm:ss&nbsp;and&nbsp;shown&nbsp;in&nbsp;Zeus&nbsp;interface.<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;musicClass&nbsp;=&nbsp;"Lead";&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;Definition&nbsp;needed&nbsp;in&nbsp;order&nbsp;to&nbsp;unlock&nbsp;the&nbsp;music&nbsp;(can&nbsp;be&nbsp;"Lead",&nbsp;"Action",&nbsp;"Stealth",&nbsp;"Calm".<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sound[]&nbsp;=&nbsp;{"music\Ambient08_Reforger.ogg",&nbsp;db+10,&nbsp;1.0};<br>
> &nbsp;&nbsp;&nbsp;&nbsp;};<br>
> };<br>
