Note: This is still WIP

# Adjusting modded items to be built individually

First things first, check if someone's already made a compatibility 'bridge' for the mod you want. We don't have a master list of them right now (TODO) but you can check the Releases page for the most prominent ones: https://github.com/WOTCStrategyOverhaul/CovertInfiltration/releases

Provided somebody has not, you can make a local bridge for your own use. An item bridge consists of three elements: Making the item finite, changing the item's cost, and assigning Covertness and Deterrence values to the item (see next section). 

## Step 1:
Find the Config folder in Prototype Armoury's mod directory. Inside that, open Items folder and there open up XComInfiltration.ini and XComStrategyTuning.ini. If you are adapting a primary or secondary weapon item, you'll also need XComWeaponTuning. To better handle multiple text files at once, I highly recommend installing Notepad++.

## Step 2:
Open up the files of the mod you are adapting and find the datanames of the item you want to make finite. The location of the datanames can be most easily found inside Localization/XComGame.int. You can find them by looking for lines that have square brackets (what we call header lines), for example `[AssaultRifle_CG X2WeaponTemplate]`. In that case, AssaultRifle_CG is the dataname. The actual name the player sees will be somewhere below the header line - here, this is the dataname for the Coil Rifle from Long War 2.

## Step 3:
Inside XComStrategyTuning.ini, find the header `[PrototypeArmoury.PATemplateMods]`. Underneath it, you should see massive blocks of lines that are all similar to each other. One block consists of `+arrMakeItemBuildable=` lines. In our example, we are going to add a line to this block like so: `+arrMakeItemBuildable=(ItemName="AssaultRifle_CG")`. There's another block of different code, `+arrKillItems=`. We're going to do the same here, but this time add `_Schematic` onto the end of the dataname: `+arrKillItems=(ItemName="AssaultRifle_CG_Schematic")`. What these commands do is signal to Prototype Armoury two things; that you want the item attached to this dataname to be built in engineering and that you want the schematic attached to this dataname to die and not show up.

## Step 4:
Now this next step will vary depending on the type of the item. If it's a primary or secondary weapon, you'll need to go to XComWeaponTuning. If it's any other type of item like a grenade, medikit, or armor, you will use XComStrategyTuning again. Now that we've made the item buildable in engineering, we need to give it requirements and costs. Create a header line at the bottom of the file like so: `[AssaultRifle_CG X2WeaponTemplate]` the second part of the header depends on the type of the item. Look in your mod's XComGame.int to find the correct template type. Underneath the header, create two lines that look something like this:

`Requirements=(RequiredTechs[0]="Coilguns", RequiredEngineeringScore=10, bVisibleIfPersonnelGatesNotMet=true)`

`Costs=(ResourceCosts[0]=(ItemTemplateName="Supplies", Quantity=18), ResourceCosts[1]=(ItemTemplateName="AlienAlloy", Quantity=3), ResourceCosts[2]=(ItemTemplateName="EleriumDust", Quantity=3))`

The exact values of the resources will depend on your personal preference. I like to take the original cost of the item and divide by 6. Hopefully the mod you're adapting will have its schematic costs and tech requirements somewhere in its config files so you can copy and paste into here, but that's far from guaranteed. You may need to dig around the script files.

## Step 5:
See `Configuring infiltration values` section.

## Conclusion
That's basically it, you just need to repeat steps 2 to 5 with every item you wish to adapt. The hardest part is finding the correct datanames for everything, which requires a bunch of research of the mod you're adapting. Best of luck!

# Configuring infiltration values
Go into Covert Infiltration's Config folder and open XComInfiltration.ini and find the `[CovertInfiltration.X2InfiltrationMod]` header. Underneath will be a bunch of blocks of `+InfilModifiers=`. The DataName field is the internal name of the element that this line is referencing. The InfilHoursAdded field is how many hours this element adds to a Covert Action or Covert Infiltration duration timer. The RiskReductionPercent field is how lessened the risk trigger chance is when this element is in the squad. Finally, the ModifyType field is what kind of element it is - item, ability, character, or category. If ModifyType is missing, then the element is assumed to be an item.

## Items
Add a line for your item, just like in this example:

`+InfilModifiers=(DataName="AssaultRifle_CG", InfilHoursAdded=12, RiskReductionPercent=5)`

You can look at the other entries in this file for some ideas on how to score these values. Generally, both values go up with heavier equipment, but InfilHoursAdded stays the same throughout tech level while RiskReductionPercent increases with tech level.

## Other Elements
Adding stats for non-item gameplay elements is very similar to items, except you add the ModifyType field at the end. Here's a few examples:

`+InfilModifiers=(DataName="SPARKSoldier", InfilHoursAdded=30, RiskReductionPercent=15, ModifyType=eIMT_Character)`

`+InfilModifiers=(DataName="Phantom", InfilHoursAdded=-9, RiskReductionPercent=0, ModifyType=eIMT_Ability)`

`+InfilModifiers=(DataName="grenade", InfilHoursAdded=0, RiskReductionPercent=2, ModifyType=eIMT_Category)`

# Custom infiltration risks

Each risk corresponds to a single SitRep. For this guide, we will make `LowVisibility` (one of the cut WOTC SitReps) into a risk

*Note: this guide doesn't cover how to make/configure a SitRep*

### Step 1
Add entry to `XComInfiltration.ini` like
```ini
[CovertInfiltration.X2Helper_Infiltration]
+FlatRiskSitReps=(FlatRiskName="CovertActionRisk_{SitRep name}", SitRepName="{SitRep name}")
```

In our example:
```ini
[CovertInfiltration.X2Helper_Infiltration]
+FlatRiskSitReps=(FlatRiskName="CovertActionRisk_LowVisibility", SitRepName="LowVisibility")
```

### Step 2
Add entry to `XComGameBoard.ini` to configure the chances
```ini
[CovertActionRisk_{SitRep name} X2CovertActionRiskTemplate]
+MinChanceToOccur=25
+MaxChanceToOccur=75
```

In our example:
```ini
[CovertActionRisk0_LowVisibility X2CovertActionRiskTemplate]
+MinChanceToOccur=25
+MaxChanceToOccur=75
```

### Step 3
Add localized display name for the risk. It goes inside `XComGame` package (`XComGame.int` for English)
```ini
[CovertActionRisk_{SitRep name} X2CovertActionRiskTemplate]
RiskName="[Human readable name for the risks UI]"
```

In our example:
```ini
[CovertActionRisk_LowVisibility X2CovertActionRiskTemplate]
RiskName="Low Visibility"
```

### Done
The risk will now be added to the standard rotation, just like CI's own risks are. If the associated SitRep has a force level restriction, it will also be accounted for when rolling the risks

Also, note that the risks pool is used to pick the negative SitRep for the assault mission

# Custom infiltration bonuses

TODO

# Mission mods

## XP scaling system

TODO
