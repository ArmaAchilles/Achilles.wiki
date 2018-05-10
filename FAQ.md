### Contents:
- [Where can I ask questions about the add-on?](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/FAQ#where-can-i-ask-questions-about-the-add-on)
- [Why can't I run Ares and Ares Mod - Achilles Expansion at the same time?](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/FAQ#why-cant-i-run-ares-and-ares-mod---achilles-expansion-at-the-same-time)
- [How do I get rid of Achilles dependency in my missions?](https://github.com/oOKexOo/AresModAchillesExpansion/wiki/FAQ#how-do-i-get-rid-of-achilles-dependency-in-my-missions)

### Questions & Answers:
#### Where can I ask questions about the add-on?
The best places to ask questions are the [BIS forum](https://forums.bistudio.com/topic/191113-ares-mod-achilles-expansion), [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=723217262) and our [Discord](https://discord.gg/kN7Jnhr).

#### Why can't I run Ares and Ares Mod - Achilles Expansion at the same time?
Since Achilles is based on Ares it is the same case as you would run two versions of the same client add-on at the same time. They would interfere with each other on the client side. In contrast, on the server side, there is no problem to allow both add-ons such that players can choose which of the two they want to use.


#### How do I get rid of Achilles dependency in my missions?
First of all, load the mission in Eden. Note that you have to load the add-ons the mission depends on in order to be able to load it. Once you loaded it, go to "save as" and make sure that you uncheck "Binarize the Scenario File". Then go to your mission folder in windows explorer and edit the mission.sqm file with a text editor. The only thing you actually have to do is to remove Achilles entries from the two arrays: "AddOns" and "AddonsMetaData".