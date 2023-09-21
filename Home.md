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