Welcome!

This page will document and mostly mirror XML docs for all relevant tools in the mod.

To begin, all you need to do is add this to your mod's Load (or any other Load method if desired):

```cs
	public override void Load()
	{
		NPCUtils.NPCUtils.AutoloadModBannersAndCritters(this);
		NPCUtils.NPCUtils.TryLoadBestiaryHelper();
	}
```

This will load the bestiary helper and critter/banner autoloaders. If you do not use one of the features, feel free to skip it.

## NPC Critter Autoloading
The `AutoloadCritter` attribute, applied to ModNPC classes, will automatically generate a critter item for the given NPC and automatically apply it to an NPC. 
Simply doing
```cs
[AutoloadCritter]
public class MyCritter : ModNPC
```

Is all that is needed. The internal name of the item will be `ModNPCNameItem`, so in this case it'd be `MyCritterItem`.

This **REQUIRES** calling `NPCUtils.NPCUtils.AutoloadModBannersAndCritters(this);` in  your Mod's `Load()` method. Subsequently, `NPCUtils.NPCUtils.UnloadMod(this);` should be called in your mod's `Unload()` to safely unload your mod.
## Bestiary Simplification
Removes all bestiary boilerplate. Rather than manually defining localized values and specifying biomes, the entry will automatically use localization and a string can be used to define biomes, events, times, visuals and invasions.
All you need for this is:
```cs
public override void SetBestiary(BestiaryDatabase database, BestiaryEntry bestiaryEntry)
{
    bestiaryEntry.AddInfo(this, "Tags Here");
}
```

This would automatically populate the bestiary with the associated localized text - which is always generated alongside the NPC's other generated text, in `Mods.YourMod.NPCs.NPCName.Entry` - and with all tags added. For example, `"Ocean Night Visuals.PumpkinMoon"` would automatically be the night ocean with a Pumpkin Moon moon.

Here are all given tags:
Biomes:
```
TheCorruption TheCrimson Surface Graveyard UndergroundJungle TheUnderworld TheDungeon Underground 
TheHallow UndergroundMushroom Jungle Caverns UndergroundSnow Ocean SurfaceMushroom UndergroundDesert 
Snow Desert Meteor Oasis SpiderNest TheTemple CorruptUndergroundDesert CrimsonUndergroundDesert
HallowUndergroundDesert HallowDesert CorruptDesert CrimsonDesert Granite UndergroundCorruption 
UndergroundCrimson UndergroundHallow Marble CorruptIce HallowIce CrimsonIce Sky NebulaPillar VortexPillar 
StardustPillar SolarPillar
```

Times:
```
DayTime NightTime
```

Events:
```
Rain SlimeRain WindyDay BloodMoon Halloween Christmas Eclipse Party Events.Blizzard Sandstorm
```

Visuals:
```
Sun Moon EclipseSun Event.PumpkinMoon Visuals.FrostMoon Meteor Rain Visuals.Blizzard
```

Invasions:
```
Goblin Pirates Martian Invasions.PumpkinMoon Invasions.FrostMoon OldOnesArmy FrostLegion
```

Tags disambiguated with a prefix, i.e. `Event.Frostmoon` may not be disambiguated; the first loaded tag under a name will be simply `FrostMoon`. Modded tags will be attached as normal.

This **REQUIRES** calling `NPCUtils.NPCUtils.TryLoadBestiaryHelper();` in order to be used properly. Subsequently, `NPCUtils.NPCUtils.UnloadBestiaryHelper();` should be called in your mod's `Unload()` to safely unload your mod.
## Banner Autoloading
Similar to AutoloadCritter, the `AutoloadBanner` attribute will automatically generate a tile and item for the associated NPC's banner.
Simply do 
```cs
[AutoloadBanner]
public class MyModNPC : ModNPC
```

to do so. The internal name of the tile and item will be `NPCNameBanner` and `NPCNameBannerItem`. For example, this NPC would have `MyModNPCBanner` as the tile and `MyModNPCBannerItem` as the item.

This **REQUIRES** calling `NPCUtils.NPCUtils.AutoloadModBannersAndCritters(this);` in  your Mod's `Load()` method. Subsequently, `NPCUtils.NPCUtils.UnloadMod(this);` should be called in your mod's `Unload()` to safely unload your mod.
## NPCLoot Tools
Finally, NPC Loot tools. NPCUtils primarily adds in tools to simplify common patterns when using NPCLoot.
There are a lot of helper methods. I will simply link the file as all of the methods are already documented; and in-IDE they are easy to use and understand as well. [Here you are if you wish to check it out.](https://github.com/GabeHasWon/NPCUtils/blob/master/LootExtensions.cs)
As an example, a common use would be
```cs
npcLoot.AddCommon(ItemID.Dirt, 10);
```

which is equivalent to 
```cs
npcLoot.Add(ItemDropRule.Common(ItemID.Dirt, 10));
```