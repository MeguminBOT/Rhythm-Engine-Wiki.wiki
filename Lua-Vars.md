# Introduction
Here is all the additional variables you can access with LUA that's not related to default Psych Engine

## Clientprefs shortcuts
 | Lua shortcut | To property | Additional Notes |
| ----------------------------------------------------- | --------------------------------|---------------------------- |
| strumlineOffsetX | ClientPrefs.strumlineOffsetX |
| strumlineOffsetY | ClientPrefs.strumlineOffsetY | 
| hitsoundVolume | ClientPrefs.hitsoundVolume | Can be used to tweak hitsound volume on different parts of a song
| hitsoundType | ClientPrefs.hitsoundType | Can be used to have different hitsounds on different parts of a song
| noteSkin | ClientPrefs.noteSkin | Can be used to change noteskin on different parts of a song
| uiSkin | ClientPrefs.uiSkin | Can be used to change uiskin on different parts of a song
| judgeCounter | ClientPrefs.judgeCounter | Can be used to modify or hide the judgement counter
| hideIcons | ClientPrefs.hideIcons | Use this with an if statement so the user can hide custom winning icons or animated icons
| staticHUD | ClientPrefs.staticHUD | You probably won't need to use this, but if you do then it's simple, when staticHUD is enabled, the HUD elements are rendered to another FlxCamera called "camStatic".
| customNoteSound | ClientPrefs.customNoteSound | Use this with an if statement so the player can choose wheter they want custom notes to play sound
| customSoundEvent | ClientPrefs.customSoundEvent | Use this with an if statement so the player can choose wheter they want custom events to play sound
| customMechanicEvent | ClientPrefs.customMechanicEvent | Use this with an if statement so the player can choose wheter they want custom mechanics |
| customStrumPlacement | ClientPrefs.customStrumPlacement | Use this with an if statement so the player can choose wheter they want your song to change position of strums |
| customSongScripts | ClientPrefs.customSongScripts | Use this so player can choose if they want scripts to run |