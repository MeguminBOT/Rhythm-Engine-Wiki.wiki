# Introduction
The ModularUI system is the first one ever made for FNF, atleast with this amount of freedom!
> Correct us if we're wrong!

## What does it do?
Players can freely rotate and move everything that's related to the UI for gameplay.

## How it works
The game reads the position and angle values from a JSON file located inside "config" folder which can be found inside the clients base folder.
There are two files:

`default_positions.json` contains like the name suggests, the default positions of the UI objects. File is also set to READ-ONLY to avoid possible modifications. It's not a super good way of storing default values but it is performance efficient, so this is what will be used for now.

`positions.json` is the one the game will always read from. 
It can be adjusted freely by either using the `Customize UI` menu in the game or manually tweaking values inside the file.

You should NEVER delete these two files as the game doesn't have a way to regenerate them _yet_

# Future plans

### Move Rating and Combo Number objects
Reason for them not being in `Customize UI` menu and still being located inside the `Adjust Delay and Combo` menu is due to the way the sprites are loaded and shown in `PlayState` and other classes, they are tighly integrated with the notes themselves and will require some extra effort to move over to our position system. 

That's why they're not movable using the Customize UI menu for the time being.

### Alpha and Resize objects
Reason for this not being added yet is the fact that it will require modifying the actual Haxelib for `FlxSprite`, `FlxBar`, `FlxObject` & `FlxText`.

### Support HTML/Web build variants
Support to temporarily store positions for HTML/Web versions of the engine.

### Support Touchscreens
Mainly because we will do Android builds and even iOS builds in the future.

### Proper Support for LUA and HScript
For now you can change values using `getPropertyFromClass` and `setPropertyFromClass`.

Using these you can call the class `ObjectPositionManager` to use the functions available inside to modify values specifically for your custom song scripts.

# Screenshots
### Customize UI Menu
![Menu](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/ModularUI%20Menu.png)

### Moving Object
![Moving an object](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/ModularUI%20Moving%20Item.png)

### Rotating Object
![Rotating an object](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/ModularUI%20Rotating%20Item.png)
