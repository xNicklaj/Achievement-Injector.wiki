## Finding FormIDs of elements
One thing that you will need to know across the board to create your own achievements is knowing how to find FormIDs. If you're an experienced modder you can skip to the next section.

<img src="https://github.com/user-attachments/assets/161926c6-d678-42d2-9ed2-1e65456c8abf" align="left"/>

Let's start by loading up the Creation Kit and let's take as example the simplest of items: Iron Dagger.

First you need to use the icon in the top-left corner of your menu to choose what plugins to load. If you're looking for items in mods you will need to load those too, in this case the Iron Dagger is defined in the base game, so let's load only "Skyrim.esm"

In the top left of the object window you can find research filter. Let's search for "IronDagger".

The first column shows you what is called _EditorID_, which is a textual ID or the item. You will never need the second and third column so let's skip to the third, which shows you what type of element that entry is, as example WEAP for weapon, QUST for quest, ANIO for animations, etc... sometimes multiple entries have a similar name but a different form type, so you want to be able to distinguish what you're looking for.

If you hover your mouse on the EditorID for a couple of seconds you will get an eight-digit hexadecimal string, called **FormID**. In this string, the first two digits (most significant digits) represent the position in the load order of the mod they are defined in, the remaining six define the relative FormID, which is mostly what you will use to create a configuration.

So in our case Iron Dagger has Editor FormID "IronDagger", absolute FormID "0001397E" and relative FormID "01397E". <br/><br/><br/><br/>

## General JSON Configuration.
Let's setup the base of the JSON configuration.
```
{
    "groupName": "Example Group",
    "plugin": "Skyrim.esm",
    "achievements": [
    ]
}
```

If you've read through the whole wiki you know that the groupName is the identifier of the group of achievements, and it will also be the Display Name in the achievement menu, and the plugin refers to base plugin that will be used to find the Absolute FormIDs given the Relative FormIDs.

This is because load orders are different for everyone, so you can't just use the absolute FormID and call it a day: mod 2A for you is probably not the same I have.

## Example 1 - Trigger an achievement when the player has a specific item in the inventory.
This type of event requires you to know the FormID of the item and what quantity of item that you want the player to have. So let's start writing that.
```
{
    "groupName": "Example Group",
    "plugin": "Skyrim.esm",
    "achievements": [
        {
            "achievementName": "Up the gullet",
            "description": "Find, buy or craft an Iron Dagger",
            "conditions": [
                {
                    "type": "ItemInInventory",
                    "formID": "0896F5",
                    "quantity": 1
                }
            ]
        }
    ]
}
```
Now when the player acquires in any way an Iron Dagger, the achievement "Up the gullet" will unlock, and the player will be notified.
This shows an important property of ItemInInventory: it doesn't matter how the player acquires the item, the only important thing is that it is acquired.

## Example 2 - Trigger an achievement when the player has acquired, over the playthrough, all the available daggers.
Now let's add a new achievement. In this case we want the player to have acquired an Iron Dagger, a Steel Dagger, a Glass Dagger, an Ebony Dagger and... well you got the point.

```
{
    "groupName": "Example Group",
    "plugin": "Skyrim.esm",
    "achievements": [
        {
            "achievementName": "Up the gullet",
            "description": "Find, buy or craft an Iron Dagger",
            "conditions": [
                {
                    "type": "ItemInInventory",
                    "formID": "01397E",
                    "quantity": 1
                }
            ]
        },
        {
            "achievementName": "Dagger Collector",
            "description": "Get all types of daggers.",
            "joinType": "AND",
            "conditions": [
                {
                    "type": "ItemInInventory",
                    "formID": "01397E",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "013986",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "0139A6",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "0139AE",
                    "quantity": 1
                }
            ]
        },
    ]
}
```
Notice now the JoinType parameter, that shows that for the achievement to be unlocked, it is required for all the conditions to be met.

This is cool, now we have an achievement that pops up if you have these four types of daggers but... what if you're making a collection of items... from other mods? Let's add a dagger from [JS Unique Utopia SE](https://www.nexusmods.com/skyrimspecialedition/mods/65394).

In the creation kit we see that the filename of the plugin is "JS Unique Utopia SE - Daggers - Johnskyrim.esp"  and we are looking for the dagger "0ECD53".

We can add it to our list using the pluginOverride property.

```
{
    "groupName": "Example Group",
    "plugin": "Skyrim.esm",
    "achievements": [
        {
            "achievementName": "Up the gullet",
            "description": "Find, buy or craft an Iron Dagger",
            "conditions": [
                {
                    "type": "ItemInInventory",
                    "formID": "01397E",
                    "quantity": 1
                }
            ]
        },
        {
            "achievementName": "Dagger Collector",
            "description": "Get all types of daggers.",
            "joinType": "AND",
            "conditions": [
                {
                    "type": "ItemInInventory",
                    "formID": "01397E",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "013986",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "0139A6",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "formID": "0139AE",
                    "quantity": 1
                },
                {
                    "type": "ItemInInventory",
                    "pluginOverride": "JS Unique Utopia SE - Daggers - Johnskyrim.esp",
                    "formID": "0ECD53",
                    "quantity": 1
                },
            ]
        },
    ]
}
```
The new condition will force the framework to look for the dagger in the specified plugin, rather than in the base plugin that we defined in the root of the JSON.