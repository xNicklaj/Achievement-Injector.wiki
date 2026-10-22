To write your first configuration file you will first want to analyze how this framework handles input and output of data.

The framework will read all the configurations present in `Data/SKSE/Plugins/AchievementsData` and will inject the achievements present in the configuration files via the event listeners that are available. Each configuration file refers to a specific plugin, but more on that later.

When an achievement is unlocked, this will be saved in `SKSE/Plugins/AchievementInjector`, and by default achievements are character-based, which means that each character will have its own savefile. It's possible to enable global achievements through the mod configuration menu. These files will contain the data regarding achievements that have been completed or that are ongoing, they will not contain achievements that haven't been started.
## Folder Structure
```
Data/SKSE/Plugins/
├── AchievementsData/
|   ├── Localizations/
|   |   ├── SkyrimSE_EN.txt
|   |   ├── SkyrimSE_IT.txt
|   |   └── ...
|   ├── Icons/
|   |   ├── SkyrimSE.dds              // group icon, same name as the json file
|   |   ├── Dawnguard.dds
|   |   ├── yourmod.dds
|   |   ├── yourmod/                  // per-achievement icons, folder named after the json file
|   |   |   └── MyIcon.dds
|   |   └── ...
|   ├── SkyrimSE.json
|   ├── ...
|   └── yourmod.json
└── AchievementInjector/
    ├── UnlockedAchievements_YOURCHARACTER.json
    └── UnlockedAchievements_GLOBAL.json   // only when global achievements are enabled in the MCM
```
## JSON file schema
In this section we will analyze the structure of the achievement files that you can implement for your own mods. For reference, we will mostly use as example the SkyrimSE.json included with the main archive.
```json
{
  "groupName": "String", // This property is the display name of the group of achievements in the achievement menu
  "plugin": "String" // This property is the name of the plugin that the forms will refer to, including the extension of the plugin (Eg. "Skyrim.esm"),
  "showInMenu": "Bool" // (Optional) Hides the achievement group from the menu, defaults to true.
  "achievements": [ // This is the list of achievements for your plugin
    {
      "achievementName": "String", // This is the display name of the achievement,
      "description": "String", // This is the description of the achievement,
      "joinType": "Enum", // (Optional) This two-state property defines whether you need all conditions to be met ("AND") or some conditions to be met ("OR"). Defaults to "OR".
      "showPopup": "Bool", // (Optional) Whether to show the popup on achievement unlock. Defaults to True.
      "showInMenu": "Bool", // (Optional) Whether to show the achievement in the achievement menu or not. Defaults to True.
      "notificationSound": "String", // Editor ID of the sound you want to trigger. Defaults to whatever the user has selected in the MCM.
      "conditions": [ // List of conditions that will be listened to for the achievement to trigger
        {
          "type": "Enum", // This defines what type of listener you want to use for this condition
          ...args,
        },
        ...
      ],
      "hideDescription": "Bool", // (Optional) Hides the description until the achievement is unlocked (unless the user enables "Show Hidden Achievements" in the MCM). Defaults to False.
      "icon": "String" // (Optional) File name of a .dds in Icons/<yourJsonFileName>/ (eg. "MyIcon.dds"). See Advanced Usage.
    }
  ]
}
```
## List of conditions and arguments
As of version 1.4.2 these are the supported conditions and their relative arguments. Keep in mind that all formids are RELATIVE FormIDs, which means that they are made of only six hex digits, and all formids are baseid UNLESS SPECIFIED OTHERWISE.

Note about backwards discovery: Not all condition types support checking whether that event has already happened or not. In the list, I specify which do.
```json
{
  "type": "QuestStageDone", // Triggers when the character completes a specific stage of a quest. Supports backwards discovery for GT.
  "formID": "String", // FormID of the quest
  "stage": "Integer", // Stage that you want the trigger to be in
  "operation": "Enum" // How the current stage is compared to `stage`: ">=" (or "GT"), "==" (or "EQ"), "<" (or "LT"), "<=" (or "LE") and "!=" (or "NE"). Defaults to >=.
},
{
  "type": "QuestObjectiveDone", // Triggers when the objective is displayed in the journal (active or completed). Also checked on save load while the objective is still displayed.
  "formID": "String", // FormID of the quest
  "objective": "Integer" // Index of the objective that should trigger
},
{
  "type": "PlayerLevel", // Triggers when the player reaches a certain level. Supports backwards discovery.
  "level": "Integer", // Level that you want your condition to trigger at
  "operation": "Enum" // (Optional) How the player level is compared to level: ">=" (or "GT"), "==" (or "EQ"), "<" (or "LT"), "<=" (or "LE") and "!=" (or "NE"). Defaults to >=.
},
{
  "type": "SkillLevel", // Triggers when the character reaches a certain level in a specific skill. Supports backwards discovery.
  "skill": "String", // Name of the skill, not case-sensitive. One of: Alchemy, Alteration, Marksman, Block, Conjuration, Destruction, Enchanting, HeavyArmor, Illusion, LightArmor, Lockpicking, OneHanded, Pickpocket, Restoration, Smithing, Sneak, Speechcraft, TwoHanded. Any other name is logged as an error and the condition can never be met.
  "level": "Integer", // Level of the skill
  "operation": "Enum" // (Optional) How the skill level is compared to level: ">=" (or "GT"), "==" (or "EQ"), "<" (or "LT"), "<=" (or "LE") and "!=" (or "NE"). Defaults to >=.
},
{
  "type": "ItemCrafted", // Triggers when the player crafts an item with a specific formid. This includes cooking, alchemy and smithing.
  "formID": "String", // FormID of the item to craft.
  "quantity": "Integer" // (Optional) How many times the item must be crafted. Defaults to 1.
},
{
  "type": "LocationDiscovery", // Triggers when the player finds a location. Supports backwards discovery.
  "formID": "String", // (Recommended) Reference FormID of the location's map marker (eg. "01BABD")
  "locationID": "String", // (Alternative to formID) Display name of the location (eg. "The Serpent Stone"). Localization suggested but not required.
  "worldspaceID": "String" // (Optional, only used with locationID) Editor ID of the worldspace (eg. Tamriel). If omitted, any worldspace matches.
},
{
  "type": "LocationCleared", // Triggers when a specific location gets cleared. Supports backwards discovery.
  "formID": "String" // FormID of the location you want to clear
},
{
  "type": "ItemInInventory", // This triggers when the player has a specific quantity of a specific item in its inventory. Supports backwards discovery if the items are in the inventory on load.
  "formID": "String", // FormID of the item you want to refer to (eg. "00000F" for Gold)
  "quantity": "Integer" // Quantity of the specific item that you want the player to have
},
{
  "type": "PlayerActivation", // Triggers when an actor with a specific reference FormID is activated by the player. Notice that static objects are also actors.
  "formID": "String", // REFERENCE Form ID of the activator
  "quantity": "Integer" // (Optional) How many times the player must activate it. Defaults to 1.
},
{
  "type": "DragonSoulAbsorbed", // Triggers when the character absorbs a specific quantity of dragon souls. Supports backwards discovery.
  "quantity": "Integer" // Quantity of dragon souls to absorb
},
{
  "type": "FirstEnterCell", // Triggers when the player first enters a cell (does not reset when the player leaves the cell)
  "cellID": "String" // FormID of the cell 
},
{
  "type": "BookRead", // Triggers when the player reads a specific book or note.
  "formID": "String", // (Recommended) FormID of the book. Takes priority over bookID.
  "bookID": "String" // (Alternative to formID) Name of the book. Localization suggested but not required.
},
{
  "type": "ActorDeath", // Triggers when the actor with the REFR formID is killed (not necessarily by the player). Supports backwards discovery.
  "formID": "String" // REFERENCE FormID of the actor
},
{
  "type": "BaseActorDeath", // Triggers when you kill a specific quantity of an enemy with the specified formid, editor ID or name.
  "name": "String", // Name of the entity (eg. Bandit) Localization suggested but not required.
  "editorID": "String", // (Optional) Editor ID of the base actor. Requires powerofthree's Tweaks, otherwise the condition is skipped. Overrides name.
  "formID": "String", // (Optional) FormID of the base actor. Overrides editorID and name.
  "quantity": "Integer" // (Optional) How many enemies of this type you need to kill. Defaults to 1.
},
{
  "type": "SpellLearned", // Triggers when the player learns a specific spell. Notice that magic powers are also considered spells in the Creation Kit. Supports backwards discovery.
  "formID": "String" // FormID of the spell to learn.
},
{
  "type": "ShoutLearned", // Triggers when the player learns a specific number of words of a shout. Supports backwards discovery.
  "formID": "String", // FormID of the shout
  "words": "Integer" // Number of words required for the achievement to unlock.
},
{
  "type": "QueryStatValue", // Triggers when the Tracked Stat event is triggered by the game (eg. Location Discover). Supports backwards discovery. All tracked stats can be found here: https://ck.uesp.net/w/index.php?title=QueryStat_-_Game&mobileaction=toggle_view_desktop
  "stat": "String", // Name of the stat
  "value": "Float", // Value to compare the stat against
  "operation": "Enum" // (Optional) How the stat is compared to value: ">=" (or "GT"), "==" (or "EQ"), "<" (or "LT"), "<=" (or "LE") and "!=" (or "NE"). Unknown values never match. Defaults to >=.
},

{
  "type": "GlobalVariableState", // Since Skyrim doesn't trigger any event for this I check this whenever data is loaded (area change, game loaded, save loaded, etc...). Supports backwards discovery.
  "formID": "String", // FormID of the variable.
  "value": "Float", // Value to compare the variable against (if it's short still use decimals, eg. 4.0 instead of 4)
  "operation": "Enum" // (Optional) How the variable is compared to value: ">=" (or "GT"), "==" (or "EQ"), "<" (or "LT"), "<=" (or "LE") and "!=" (or "NE"). Unknown values never match. Defaults to >=.
},

{
  "type": "AchievementUnlocked", // This event gets triggered when an achievement is unlocked. Useful if you want a "unlock all achievements" condition. Supports backwards discovery.
  "achievement": "String", // Name of the achievement to unlock
  "group": "String" // (Optional) Name of the json file containing the achievement. It defaults to the current json file, so if you want to refer to your achievements you can leave it blank.
},
{
    "type": "ObjectState", // This will trigger when the player changes worldspace or a save is loaded, and check the state of the object reference. Supports backwards discovery.
    "formID": "String", // FormID of the object to analyze
    "enabled": "Boolean" // State of the object reference (true for enabled, false for disabled).
},
{
    "type": "PapyrusBinding", // This is a pseduo-condition, meaning that it won't listen for anything but will allow the framework to detect the achievement as enabled to be then triggered via papyrus. Doesn't support backwards discovery.
},
{
    "type": "HasPerk", // Triggers when the player has a specific perk. Checked on save load and whenever any menu closes (e.g. after leaving the skill tree). Supports backwards discovery.
    "formID": "String" // FormID of the perk
},
{
    "type": "HasPerks", // Triggers when the player has at least a certain number of perks from a list. Checked on save load and whenever any menu closes. Supports backwards discovery.
    "perks": ["String", "String", ...], // FormIDs of the perks
    "threshold": "Integer" // How many of the listed perks the player needs to have
},
{
    "type": "PlayerCrime", // Triggers when the player's bounty reaches a certain amount in EVERY listed faction (crime faction, eg. Whiterun Hold). Checked on save load and whenever a bounty stat changes. Supports backwards discovery.
    "factions": ["String", "String", ...], // FormIDs of the crime factions. If one of them can't be found, the condition will never trigger.
    "threshold": "Integer" // Minimum bounty in each faction
},
{
    "type": "WorldspaceDiscovery", // Triggers when the player has discovered a certain number of map markers in a worldspace. Checked on save load and whenever a location is discovered. Supports backwards discovery.
    "worldspaceID": "String", // Editor ID of the worldspace (eg. Tamriel, DLC2SolstheimWorld)
    "requiredCount": "Integer" // Number of discovered locations required
},
{
    "type": "SpellCast", // Triggers when the player casts a spell. Only casts the game announces count: hand casts, shouts and powers. For spells a script casts on the player, use MagicEffectApplied instead. Progress is saved.
    "formID": "String", // FormID of the spell
},
{
    "type": "MagicEffectApplied", // Triggers when a magic effect lands on the player, whatever cast it (including scripts). Progress is saved.
    "formID": "String", // FormID of the MAGIC EFFECT, not the spell. If the spell has several effects, add one condition per effect.
},
{
    "type": "FactionRank", // Triggers when the player is in a faction at a certain rank or higher. Checked on save load and whenever any menu closes, so it also works for factions added by other mods. Supports backwards discovery.
    "formID": "String", // FormID of the faction
    "rank": "Integer" // (Optional) Minimum rank in the faction. Defaults to 0 (plain membership).
},
{
    "type": "ItemEquipped", // Triggers when the player equips an item, or is already wearing it when the save loads. It does not reset when the item is unequipped, so several of these with "AND" means "has worn each at some point". Supports backwards discovery.
    "formID": "String" // FormID of the item
},
{
    "type": "PapyrusVariable", // Triggers when an integer variable or property on a form's script reaches a value. Checked on save load and whenever any menu closes. Supports backwards discovery.
    "formID": "String", // FormID of the form the script is attached to (eg. a quest)
    "script": "String", // Name of the script
    "variable": "String", // Name of the integer variable or property
    "value": "Integer" // Minimum value of the variable
},
{
  "type": "CustomSkillLevel", // Triggers when a skill from Custom Skills Framework (3.0+) reaches a certain level. Requires Custom Skills Framework, otherwise the condition never triggers. Checked when a custom skill increases and whenever any menu closes. Supports backwards discovery.
  "skill": "String", // ID of the custom skill, as set in its Custom Skills Framework json (if the json has no "id", the file name is used)
  "level": "Integer" // Level of the skill
},
{
  "type": "ConditionsMet", // Triggers when a certain number of the conditions in its list are met. The list can contain conditions of any type, including another ConditionsMet. Progress is saved. See Advanced Usage.
  "quantity": "Integer", // How many of the listed conditions need to be met. It must be between 1 and the number of conditions in the list.
  "conditions": [ ... ] // The conditions, written exactly like the conditions of an achievement. "live" and "negate" are not supported here.
}
```
Keep in mind I'm always looking to add more events, my intention is to finish all the game achievements and then start adding additional events and user-requested events. If property names change, I will try to keep old files working.

With these informations and the examples that you can find in the [code](https://github.com/xNicklaj/Achievement-Injector/tree/main/Skyrim/Data/AchievementsData) advanced users will surely be able to create your own achievements. 
If, instead, you still feel confused, you can head over to the [Examples section](https://github.com/xNicklaj/Achievement-Injector/wiki/02-%E2%80%90-Examples) of the wiki where I guide you step-to-step on how to write your first achievements.

For any other question you can contact me either on github, Nexusmods (ItsNicklaj) or Discord (@Nicklaj).