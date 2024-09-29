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
