This page will describe the changelog for mod authors. This means that here you won't find informations about bug fixes but about API additions and changes.

## 1.4.2 (upcoming):
- You can now use the `ConditionsMet` condition, which triggers when a certain number of the conditions in its list are met. It takes `quantity` and `conditions`, and it can be nested. See Advanced Usage.
- An achievement is now skipped, with the reason written in the log, if it has no conditions, if any of its conditions is invalid or if any of the plugins it refers to is not loaded. This means you can ship achievements for optional mods in the same json. See Advanced Usage.
- You can now use the C++ API: an SKSE message that is broadcast when an achievement unlocks, and an interface to check whether an achievement is unlocked, unlock it, and list groups and achievements. See "03 - API".
- You can now use `IsAchievementUnlocked(String name, String group)` in `AchievementInjectorScripts`.

## 1.4.1:
- You can now use the operation property in the `GlobalVariableState` and `QueryStatValue` conditions. Accepted values are `>=` (or `GT`) and `==` (or `EQ`). It defaults to `>=`, so existing achievements are unaffected.
- `PlayerLevel`, `SkillLevel` and `QuestStageDone` now accept the `operation` property, and all conditions with an `operation` now also accept `<` (`LT`), `<=` (`LE`) and `!=` (`NE`).
- You can now use `quantity` in the `PlayerActivation` and `ItemCrafted` conditions. It defaults to 1.
- You can now set `"live": true` on supported state-based conditions to make them non-latching, and `"negate": true` to invert them. See Advanced Usage.
- You can now set `pluginOverride` on an achievement. Its conditions inherit it unless they set their own.
- The locale suffix of localization files is now case-insensitive.

## 1.4.0:
- You can now use the `SpellCast` condition, which triggers when the player casts a spell. It takes `formID` and an optional quantity (default 1).
- You can now use the `MagicEffectApplied` condition, which triggers when a magic effect is applied to the player. It takes `formID` and an optional quantity (default 1).
- You can now use the `PapyrusVariable` condition, which checks the value of a variable in a Papyrus script. It takes `formID`, script, variable and an integer value.
- You can now use the `FactionRank` condition, which checks the player's rank in a faction. It takes `formID` and an optional rank (default 0).
- You can now use the `ItemEquipped` condition, which triggers when the player equips an item. It takes `formID`.
- You can now use the `CustomSkillLevel` condition for skills added by Custom Skills Framework 3.0+. It takes skill and level.
- You can now localize `groupName` by setting it to a `$key`.

## 1.3.0:
- You can now use the `HasPerk` condition, which checks whether the player owns a perk. It takes `formID`.
- You can now use the `HasPerks` condition, which checks whether the player owns enough perks from a list. It takes perks (a list of FormIDs) and threshold.
- You can now use the `PlayerCrime` condition, which counts crimes committed against a list of factions. It takes factions (a list of FormIDs) and threshold.
- You can now use the `WorldspaceDiscovery` condition, which counts the locations discovered in a worldspace. It takes `worldspaceID` and requiredCount.
- You can now use `formID` in the `LocationDiscovery` condition. `locationID` and `worldspaceID` are now optional, and omitting `worldspaceID` matches any worldspace.
- `ActorDeath` and `PlayerActivation` now match by FormID, and `PlayerActivation` only counts activations made by the player.
- `BaseActorDeath` now also counts actors spawned from leveled lists.
- `SpellLearned` now detects spells added without a spell tome.
- `SkillLevel` now accepts skill names in any case.
- Saved progress is now keyed by group as well as achievement name, so two groups can use the same achievementName.
- Achievement files that are malformed or have unusable parameters are now logged and skipped instead of breaking the load.
## 1.2.0:
- Localization now applies to Papyrus API results.
## 1.1:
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
