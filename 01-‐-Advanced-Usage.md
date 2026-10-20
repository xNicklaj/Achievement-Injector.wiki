## Plugin Override
All formids in conditions usually refer (and are checked against) to the plugin defined in the root structure, however, there is a way to override the plugin per-condition. As example, say that actor 01A67B is in "MyPlugin.esp", you can simply use:
```
"conditions": [
  {
    "type": "ActorDeath",
    "formID": "01A67C",
    "pluginOverride": "MyPlugin.esp"
  }
],
```
Plugin overrides can also be set on the achievement itself. Every condition of that achievement inherits it, unless the condition sets its own `pluginOverride`. The priority is condition > achievement > group.
```
{
  "achievementName": "My Achievement",
  "pluginOverride": "MyPlugin.esp",
  "conditions": [ ... ]
}
```
## Condition quantities
As of 1.3.1 some conditions support an attribute that specifies how many time that specific condition must be met. This is useful for actions that the player has to do many times, as example killing the same kind of enemy many times. Here's how it works:
```
"conditions": [
  {
    "type": "SpellCast",
    "formID": "012FCD",
    "quantity": 10
  }
],
```
This will make the achievement unlock when the player has cast "Flames" 10 times (not consecutively).
Currently these conditions support quantities: `ItemInInventory`, `DragonSoulAbsorbed`, `BaseActorDeath`, `SpellCast`, `MagicEffectApplied`, `PlayerActivation` and `ItemCrafted`
## Live and negated conditions
Normally a condition latches: once it is met, it stays met. Setting `"live": true` makes a condition non-latching instead: it is re-checked every time another condition of the same achievement fires, and only counts if it is true at that moment. `"negate": true` implies `live` and inverts the result, so the condition is met while the check is false.
```
"conditions": [
  {
    "type": "QuestStageDone",
    "formID": "0130D4",
    "stage": 20
  },
  {
    "type": "ItemEquipped",
    "formID": "012EB7",
    "negate": true
  }
],
```
This unlocks when quest stage 20 is reached while the player does not have that item equipped.

Live and negate are supported by: `HasPerk`, `HasPerks`, `ItemEquipped`, `ItemInInventory`, `FactionRank`, `GlobalVariableState`, `QueryStatValue`, `ObjectState`, `QuestStageDone`, `QuestObjectiveDone`, `SpellLearned` and `ShoutLearned`. Other conditions are skipped with a warning in the log.

Live conditions never trigger an unlock by themselves, so an achievement needs at least one non-live condition (otherwise it can never unlock and a warning is logged).
## Working with localizations
If you want to localize your achievements, you can put your localizations in `Data/SKSE/Plugins/AchievementsData/Localizations`.

The localization must have the same name of your JSON file and also contain the first two letters of the language to localize, so for `SkyrimSE.json`, my english localization will be `SkyrimSE_EN.txt`.

Localization files are text files that contain a key/value pair for each line, where the key starts with a $ sign, and the separator between key and value is a tab, so as example:
```
$Unbound Name   Unbound
$Unbound Desc   Complete "Unbound"
$Bleak Name     Bleak Falls Barrow
$Bleak Desc     Complete "Bleak Falls Barrow"
```
is a proper localization for the first two skyrim achievements.

In your JSON file you can call localization by simply inserting $key inside strings. Note that while name and description are always localized, the conditions properties are only localized in those context where they are supposed to be localized.

As example there is no reason for formids to support localization, however if a condition depends on a specific location NAME that can therefore change based on the language, that property supports localization, and while it's not necessary for you to localize it, it would probably be best practice to do so. Examples of such conditions are BaseActorDeath, LocationDiscovery and BookRead, that depend respectively on the name of the base actor, the name of the location and the name of the book.

## Hidden descriptions
Most of the achievement platforms support one way or another to hide the description of your achievement until unlocked. I've implemented the same in achievement injector. All you have to do is add:
```
"hideDescription": true
```
to the structure of your achievement. The users will be able to see the description, if they choose to do so by enabling "Show Hidden Achievements" in the MCM menu.

Example:
```
{
	"achievementName": "The last one standing",
	"description": "Defeat all members of the Sinister Seven",
        "hideDescription": true,
	"conditions": [
		{
			"type": "QuestStageDone",
			"formID": "0130D4",
			"stage": 20
		}
	]
}
```

## Custom rewards
It's possible to setup custom rewards for unlocked achievements. Adding these structures to `onUnlock`.
```
{
  "type": "command", // Run a command on unlock
  "command": "coc qasmoke" // Command to run
},
{
  "type": "papyrus", // Run a function inside a papyrus script on unlock (doesn't work yet)
  "script": "scriptname", // Name of the script
  "function": "function_name" // Name of the function
}
```

This structure can be assigned both inside an achievement, in case you want this to run when an achievement is unlocked, or inside a condition, if you want this to trigger when that specific condition is unlocked.
## PapyrusAPI
With PapyrusAPI you can unlock achievements via Papyrus code. You will need to calle the function `UnlockAchievement(String name, String group)` in `AchievementInjectorScripts`.
The framework discards listeners on achievements that don't have any condition, so you I've introduced a new pseudo-condition type:
```
{
    "type": "PapyrusBinding", // This is a pseduo-condition, meaning that it won't listen for anything but will allow the framework to detect the achievement as enabled to be then triggered via papyrus. Doesn't support backwards discovery.
}
```
In your Papyrus script you should call `AchievementInjectorScripts.UnlockAchievement("Achievement Name", "Group")` where Group is the name of the file (without the extension) containing the achievement (I.E to unlock something in Dawnguard.json, the name of the Group is Dawnguard).
## Unlock Achievements via console commands
If [Console Utils Extended](https://www.nexusmods.com/skyrimspecialedition/mods/133569) is properly installed it is possible to use this command to unlock achievements:
```
ai uach --name "Achievement Name" --group "AchievementGroup"
```
Where the names is the display name of the achievement and the group is the name of the file (SkyrimSE, Dawnguard, etc...).
## Icons
It's possible to define your own icons for your achievement groups. To do so, place a .dds file with a size of 512x512 (px) and the same name as your json file as shown in the folder structure. The compression should be at most BC3. If your icon isn't displayed **make sure** you're using at most BC3. BC5 and BC7 are currently not supported.

This is recommended to make your groups appear more unique to the end user, however, the framework will use a default icon in case one isn't found.
## Achievement Icons
To use custom, per-achievement icons you need to set the property "icon":
```json
{
    "achievementName": "MyAchievement",
    "description": "MyDescription",
    "icon": "MyIcon.dds",
    "conditions": [ ... ]
}
```
The path in which you need to place your icon is tied to the name of your json file. If your json file is named MyAchievements.json, you will have to place your icon in `Data/SKSE/AchievementsData/Icons/MyAchievements/MyIcon.dds`. This was made to avoid name collisions between different achievement groups.

NOTE That if you use the old positioning outside of the SKSE folder, this is not supported, since that's supposed to act as a compatibility layer, not a definitive solution. Move your stuff to `SKSE/Plugins/AchievementsData`.