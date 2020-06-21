# WORKSHOP INSTALLATION

Starting with CI Beta 3 we decided to switch to workshop's new "unlisted" option for distribution of the beta versions (note: if you prefer local installation, we still upload the ZIPs in GitHub releases). 

* Uninstall any previous versions of Covert Infiltration, its dependencies, and especially the Highlander that you have installed locally (**delete** them from your Mods folder)
* Install the [Alternative Mod Launcher](https://github.com/X2CommunityCore/xcom2-launcher/wiki/Installation), because Firaxis recently updated the vanilla launcher and it's having some problems.

### Highlander

* **Unsubscribe** from [X2WOTCCommunityHighlander](https://steamcommunity.com/workshop/filedetails/?id=1134256495) and [[BETA] X2WOTCCommunityHighlander](https://steamcommunity.com/sharedfiles/filedetails/?id=1796402257)
* Subscribe to our custom Highlander, either [normal mode](https://steamcommunity.com/sharedfiles/filedetails/?id=2122546411) or [debug mode](https://steamcommunity.com/sharedfiles/filedetails/?id=2122552537). Our highlander has everything the v1.21.1 beta highlander does, which means **all mods that require beta or normal highlander will work properly**
* If you have the **Alien Hunters** DLC then subscribe to [Alien Hunters Highlander Plugin](https://steamcommunity.com/sharedfiles/filedetails/?id=2126773442)

### Covert Infiltration

* **WOTC** DLC is required, **TLP** DLC is recommended but not necessary
* Subscribe to [Covert Infiltration Beta 3](https://steamcommunity.com/sharedfiles/filedetails/?id=2135314482) and all its dependencies

### Standalone Mods or Bridge Mods

[Standalone Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=2136698943) are pieces of Strategy Overhaul that function well on their own without the rest of the collection. Find the ones you want and subscribe to them and their dependencies, no extra fuss needed.

[Bridge Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=2136694886) are adapters that take incompatible mods and make them play nice with Prototype Armory (convert items to individual build) and Covert Infiltration (integration with infiltration mechanics). If you have just Prototype Armory, the infiltration part will be ignored. All of them require PA/CI and the mod they're adapting. If there isn't a bridge mod available for a mod that's incompatible, you can head over to the [Technical Compatibility](https://github.com/WOTCStrategyOverhaul/CovertInfiltration/wiki/Compatibility-(Technical)) wiki page to see how to make a bridge of your own.

# MANUAL INSTALLATION

Note that Mac and Linux users cannot locally install mods and must use the Steam Workshop.

### Covert Infiltration

* **WOTC** DLC is required
* Subscribe to [Open Squad Select at any time](https://steamcommunity.com/sharedfiles/filedetails/?id=1529472981)
* Subscribe to [robojumper's Squad Select](https://steamcommunity.com/sharedfiles/filedetails/?id=1122974240)
* Subscribe to [Better Second Wave Mod Support](https://steamcommunity.com/sharedfiles/filedetails/?id=1149493976)
* Subscribe to [Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=667104300)
* **Unsubscribe** from [X2WOTCCommunityHighlander](https://steamcommunity.com/workshop/filedetails/?id=1134256495) and [[BETA] X2WOTCCommunityHighlander](https://steamcommunity.com/sharedfiles/filedetails/?id=1796402257)

Download the zipped mod from the [releases](https://github.com/WOTCStrategyOverhaul/CovertInfiltration/releases) section, as well as the latest [highlander build](https://github.com/WOTCStrategyOverhaul/X2WOTCCommunityHighlander/releases).

Extract the zips into `[steam install folder]\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods`. If the `Mods` folder doesn't exist, create it. If your highlander folders have `final-release` or `more-logging` at the end of their names, then you need to go into those folders and drag the inner folder out of them. It should look like this (note that the filepath and folder names must be exact or you will crash):

![](https://i.imgur.com/aXWU5BZ.png)

Enable the 2 mods in the launcher as well as all the dependencies, then enjoy the game!

### Standalone Mods or Bridge Mods

Standalones or Bridges are installed the same way as Covert Infiltration, except without all the dependencies and the custom highlander. This is how your `Mods` folder will look like with CI and a few bridges:

![](https://i.imgur.com/6eN90AU.png)

Standalone and Bridge mods can be found on our [Github Organization](https://github.com/WOTCStrategyOverhaul/) page. Find and click on the repository that holds the submod you want, then click the Releases tab to view the latest build.