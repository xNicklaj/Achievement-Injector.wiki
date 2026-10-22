This page is for mod authors who want their own plugin to talk to Achievement Injector. If you only want to write achievements you don't need any of this, head over to "00 - Getting started".

There are three things you can do from a C++ (SKSE) plugin: get notified when an achievement unlocks, ask whether an achievement is unlocked, and read the list of achievements to build your own UI on top of it. Papyrus can do some of it too, more on that at the end.

## Getting the header
Everything is in a single header, [AchievementInjectorAPI.h](https://github.com/xNicklaj/Achievement-Injector/blob/main/api/AchievementInjectorAPI.h). Copy it in your project, there's nothing to link: it only needs the SKSE/CommonLibSSE headers you already have.

Keep in mind that the API is available from version 1.4.2.

## Identifying an achievement
Wherever the API asks for a `group` and a `name`:
- `group` is the name of the json file that contains the achievement, without the extension (I.E for Dawnguard.json it's `Dawnguard`).
- `name` is the `achievementName`. It is not case-sensitive and, if your json uses a `$key`, you can pass either the key or the localized text.

Everything is about the character that is currently loaded, so don't ask before a save is loaded.

## Listening for unlocks
When an achievement unlocks the framework broadcasts an SKSE message. You don't need to request anything, just listen to messages coming from `AchievementInjector`:
```cpp
#include "AchievementInjectorAPI.h"

void OnAchievementInjector(SKSE::MessagingInterface::Message* msg) {
    if (msg->type != AchievementInjectorAPI::kUnlocked) return;
    auto* e = static_cast<AchievementInjectorAPI::UnlockedMessage*>(msg->data);
    logger::info("{} unlocked {} / {}", e->plugin, e->group, e->name);
}

// in SKSEPluginLoad
SKSE::GetMessagingInterface()->RegisterListener(AchievementInjectorAPI::kPluginName, OnAchievementInjector);
```
The message carries:
```cpp
struct UnlockedMessage {
    const char* group;   // json file name, without the extension
    const char* name;    // achievement name, localized if the json used a "$key"
    const char* plugin;  // plugin the achievement belongs to
    bool retroactive;    // true when the unlock was found while loading a save, not earned in play
};
```
Some things to know:
- The event fires on every unlock, whether the popup is shown or not (`showPopup`, or the popup being disabled in the MCM, doesn't matter).
- When a save is loaded, achievements that the character had already earned the conditions for are unlocked right away. Those come with `retroactive = true`, so if you only care about unlocks that happen while playing, ignore them.
- The strings are only valid while your callback is running. Copy what you need to keep.
- The callback runs on the thread that evaluated the condition, which is not necessarily the main thread. If you need to touch the game, queue a task with `SKSE::GetTaskInterface()`.
- One unlock can trigger others (an `AchievementUnlocked` condition, or a `ConditionsMet` that counts it), so you can get several messages in a row for a single action.

## Asking questions
To call functions you need to request the interface first. It's not available while the other plugins are still loading, so do it on `kPostLoad` or later.
```cpp
auto* api = AchievementInjectorAPI::RequestInterface(); // null if Achievement Injector is missing or older than 1.4.2
if (api && api->IsUnlocked("SkyrimSE", "Unbound")) {
    // ...
}
```
`RequestInterface()` gives you the whole interface, `IAchievementInjector`. The list of groups and achievements is ready after `kDataLoaded`, while whether they are unlocked or not is only known once a save is loaded.

### Checking and unlocking
```cpp
uint32_t GetVersion();
bool IsUnlocked(const char* group, const char* name);
bool Unlock(const char* group, const char* name);
int64_t GetUnlockTime(const char* group, const char* name);
```
- `IsUnlocked` tells whether the loaded character has that achievement.
- `Unlock` unlocks it as if its conditions were met, the same as `UnlockAchievement` in Papyrus. It returns false only if the group or the achievement doesn't exist. Unlocking something that's already unlocked does nothing.
- `GetUnlockTime` returns the unix time at which the character unlocked it, or -1 if it's locked or doesn't exist.

### Listing
```cpp
uint32_t GetGroupCount();
size_t   GetGroupId(uint32_t i, char* buf, size_t size);
uint32_t GetAchievementCount(const char* group);
uint32_t GetUnlockedCount(const char* group);
size_t   GetAchievementName(const char* group, uint32_t i, char* buf, size_t size);

size_t GetDescription(const char* group, const char* name, char* buf, size_t size);
bool   IsHidden(const char* group, const char* name);
```
- Groups and achievements are listed by index, starting from 0. This includes the ones that are hidden in the menu (`showInMenu`). The achievements of a group are in the same order as in its json file, but the order of the groups can change while the game is running, so don't store group indexes: store the group id.
- `GetAchievementCount` is the total of a group, `GetUnlockedCount` is how many of them are unlocked.
- `IsHidden` tells whether the description is hidden until the achievement is unlocked (`hideDescription`).

Functions that return text copy it in a buffer that you provide and return the full length of the text, the same way `snprintf` does. The text is always null-terminated when `size` is more than 0, and it's cut if your buffer is too small. If you pass `nullptr` and `0` you only get the length, so you can measure first:
```cpp
auto len = api->GetDescription(group, name, nullptr, 0);
std::string description(len, '\0');
api->GetDescription(group, name, description.data(), len + 1);
```
Anything that doesn't exist (an unknown group, an index that's too high, a `nullptr`) returns 0, -1 or false depending on the function, it will never crash.

As an example, this lists every achievement of the character:
```cpp
for (uint32_t g = 0; g < api->GetGroupCount(); ++g) {
    char group[128];
    api->GetGroupId(g, group, sizeof(group));
    for (uint32_t i = 0; i < api->GetAchievementCount(group); ++i) {
        char name[128];
        api->GetAchievementName(group, i, name, sizeof(name));
        logger::info("{} / {}: {}", group, name, api->IsUnlocked(group, name) ? "unlocked" : "locked");
    }
}
```

## Versions
The interface will never be reordered. When I add something it goes at the end, so a plugin compiled against an older header keeps working with newer versions of Achievement Injector. The other way around isn't true, but you don't have to worry about it unless you use something added after 1.4.2: for those I'll say in which version they appear, and you can check `GetVersion()`.

If you used `IAchievementInjectorV1`, `IAchievementInjectorV2` or `RequestInterfaceV2()` from 1.4.2, replace them with `IAchievementInjector` and `RequestInterface()`. Your plugin keeps working as it is, it's only the names that changed.

## Papyrus
Papyrus has less than C++ but the basics are there, in `AchievementInjectorScripts`:
```
Bool Function IsAchievementUnlocked(String name, String group) Global Native
Function UnlockAchievement(String name, String group) Global Native
Int[] Function GetVersion() Global Native
```
Notice that here the name comes before the group, the opposite of the C++ functions. `GetVersion` returns the major, minor and patch of the installed version. See "01 - Advanced Usage" for more about unlocking via Papyrus.
