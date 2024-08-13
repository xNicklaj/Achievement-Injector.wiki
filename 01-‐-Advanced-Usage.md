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
