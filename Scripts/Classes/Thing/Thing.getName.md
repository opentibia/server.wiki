Returns the name of the thing.

    [[String]] [[Thing]].getName()


Return Value
============

Returns the name of the thing. This is either the name of the item (without the count / article) or the name of the player / creature.

If you want the name of an item including the article, use [[Item.getLongName]].

Examples
========

A simple command that displays the name of the item in one of the player's hands.

```lua
    local cmd = Command:new("GetItemName")
    cmd.words = "/getitemname"

    function cmd.handler(event)
        event.creature:sendNote("You are holding '" .. event.creature:getInventoryItem(SLOT_HAND) .. "'.")
    end

    -- Registers the name of the item
    cmd:register()
```