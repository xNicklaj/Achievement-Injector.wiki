This page will describe the changelog for mod authors. This means that here you won't find informations about bug fixes but about API additions and changes.

## 1.1 (upcoming):
- You can now use **EditorIDs** in `BaseActorDeath` to select the actor. The property name for this is `editorID`. The priority order for property usage is `FormID > EditorID > Name`.
- You can now use the `ObjectState` condition, which will analyze whether an object is enabled or not. 

## 1.0:
- Initial release

## Beta wiki
This page will show the upcoming features and will be merged in the wiki once the upcoming version is released.
## ObjectState
```
{
    "type": "ObjectState", // This will trigger when the player changes worldspace or a save is loaded, and check the state of the object reference. Supports backwards discovery.
    "formID": "String", // FormID of the object to analyze
    "enabled": "Boolean", // State of the object reference (true for enabled, false for disabled).
}
```