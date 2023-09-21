# Welcome to the slotify wiki!

## Example Datapack

## JSON Structure
### "target_type"
The "target_type" can either be "menu_class", "menu_id", "screen_title" or "screen_class", depending on which GUI you want to modify. The latter two do not support slot modifications.

The "target" defines which GUI is being targeted, when "menu_class" is the target type, you will need an obfuscated class path.
```
    "target_type": "menu_class",  
    "target": "net.minecraft.class_1723"
```

If the "target_type" is set to "menu_id", you will need to use one of the predefined GUI names as the "target", the full list can be found [further down]().
```
    "target_type": "menu_id",  
    "target": "generic_9x6"
```

When using "screen_title" as your "target_type" you can either use translation strings or the screen name shown ingame as the "target".
```
    "target_type": "screen_title",  
    "target": "container.enderchest"
```

The "target_type" "screen_class" refers to specific screen classes and needs the screen class name as the "target".
```
    "target_type": "screen_class",  
    "target": "net.minecraft.client.gui.screen.inventory.SignEditScreen"
```
Do note that "screen_title" takes priority when layered with "menu_id"

### "slot_modifiers"
Slot modifiers can be used to tweak the position of the specified GUI's slots on screen.
   