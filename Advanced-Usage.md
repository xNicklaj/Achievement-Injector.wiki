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