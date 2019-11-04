Note: This is still WIP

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

# Adjusting items to be built individually

TODO