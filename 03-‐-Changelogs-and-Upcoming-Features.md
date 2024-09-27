This page will describe the changelog for mod authors. This means that here you won't find informations about bug fixes but about API additions and changes.

## 1.1 (upcoming):
- You can now use **EditorIDs** in `BaseActorDeath` to select the actor. The property name for this is `editorID`. The priority order for property usage is `FormID > EditorID > Name`.
- You can now use the `ObjectState` condition, which will analyze whether an object is enabled or not. 
- You can now use trigger achievements via PapyrusAPI with the function `UnlockAchievement` in `AchievementInjectorScript`.
- You can now set `showInMenu` in the Achievement scope to hide only a specific achievement. The group-wide property `showAchievements` has also been changed to `showInMenu` to make it more coherent.
- You can now use `formID` in BookRead condition.
- You can now use console command to unlock achievements if [Custom Console](https://www.nexusmods.com/skyrimspecialedition/mods/113094) is installed.
- You can now set custom icons per each achievement. 
## 1.0:
- Initial release

## Beta wiki
This page will show the upcoming features and will be merged in the wiki once the upcoming version is released.
## ObjectState
```
{
    "type": "ObjectState", // This will trigger when the player changes worldspace or a save is loaded, and check the state of the object reference. Supports backwards discovery.
    "formID": "String", // FormID of the object to analyze
    "enabled": "Boolean" // State of the object reference (true for enabled, false for disabled).
}
```
## PapyrusAPI
With PapyrusAPI you can unlock achievements via Papyrus code. You will need to calle the function `UnlockAchievement(String name, String group)` in `AchievementInjectorScript`.
The framework discards listeners on achievements that don't have any condition, so you I've introduced a new pseudo-condition type:
```
{
    "type": "PapyrusBinding", // This is a pseduo-condition, meaning that it won't listen for anything but will allow the framework to detect the achievement as enabled to be then triggered via papyrus. Doesn't support backwards discovery.
}
```
In your Papyrus script you should call `AchievementInjectorScripts.UnlockAchievement("Achievement Name", "Group")` where Group is the name of the file (without the extension) containing the achievement (I.E to unlock something in Dawnguard.json, the name of the Group is Dawnguard).
## Unlock Achievements via console commands
If [Custom Console](https://www.nexusmods.com/skyrimspecialedition/mods/113094) is properly installed it is possible to use this command to unlock achievements:
```
ai uach --name "Achievement Name" --group "AchievementGroup"
```
Where the names is the display name of the achievement and the group is the name of the file (SkyrimSE, Dawnguard, etc...).
## Custom Icons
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