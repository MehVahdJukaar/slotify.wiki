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
Slot modifiers can be used to tweak the position of the specified GUI's slots on screen. The slots numbers are the ones vanilla minecraft assigns each slot, forfiguring out which slot has which number, you can use [this website](https://wiki.vg/Inventory)
They can be defined either as an integer,
```
    "slot_modifiers": [  
      {  
      "slots": 0,  
      "x_offset": -20,  
      "y_offset": 22  
    }
```

as an array of integers
```
    {  
      "slots": [1,2,3,4],  
      "x_offset": 27,  
      "y_offset": -11  
    }
```
or as a string formatted as "[slot]->[slot]".
```
    {
      "slots": "5->8",  
      "x_offset": 36,  
      "y_offset": -1,  
      "color": "#696969",  
      "color2": "#tf67hj"  
    }
```
The specified slots' locations can be modified using "x_offset" and "y_offset" with an integer.\
Their hover color can be changed using "color", "color2" and the #hexcode as a string.

The "special_offsets" currently only includes "player" (the survival inventory player model), which can be modified in the same way as slots (excluding color).
```
    "special_offsets": {  
    "player": {  
      "x_offset": 35,  
      "y_offset": 0  
      }  
    }
```