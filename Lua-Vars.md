# Introduction
Here is all the additional variables you can access with LUA that's not related to default Psych Engine
Additional Notes column contains some use cases for the shortcut. All shortcuts can be used with "if/else" statements as well.

## Clientprefs shortcuts
 | Lua shortcut | To property | Additional Notes |
| ----------------------------------------------------- | --------------------------------|---------------------------- |
| strumlineOffsetX | ClientPrefs.strumlineOffsetX | Probably won't need to use this, but it's an offset for the Strumline position on the X axis
| strumlineOffsetY | ClientPrefs.strumlineOffsetY | Probably won't need to use this, but it's an offset for the Strumline position on the Y axis
| hitsoundVolume | ClientPrefs.hitsoundVolume | Can be used to tweak hitsound volume on different parts of a song
| hitsoundType | ClientPrefs.hitsoundType | Can be used to have different hitsounds on different parts of a song
| noteSkin | ClientPrefs.noteSkin | Can be used to change noteskin on different parts of a song
| uiSkin | ClientPrefs.uiSkin | Can be used to change uiskin on different parts of a song
| judgeCounter | ClientPrefs.judgeCounter | Can be used to enable or disable the Judgement Counter
| underlay | ClientPrefs.underlay | Can be used to modify the underlay opacity value. Value range: 0-1, increase or decrease incrementally in 0.1 steps
| hideIcons | ClientPrefs.hideIcons | Use this with an "if statement" so the user can hide custom winning icons or animated icons
| staticHUD | ClientPrefs.staticHUD | You probably won't need to use this, but if you do then it's simple, when staticHUD is enabled, the HUD elements are rendered to another FlxCamera called "camStatic"
| disableStages | ClientPrefs.disableStages | Use this with an "if statement" in case your script adds things to the stage, so people with stages disabled truly get the stage disabled.  Use for scripts in 'data' or 'scripts'. (Not needed if script is placed inside the 'stages' folder).
| customNoteSound | ClientPrefs.customNoteSound | Use this with an "if statement" so the player can choose wheter they want custom notes to play sound
| customSoundEvent | ClientPrefs.customSoundEvent | Use this with an "if statement" so the player can choose wheter they want custom events to play sound
| customMechanicEvent | ClientPrefs.customMechanicEvent | Use this with an "if statement" so the player can choose wheter they want custom mechanics |
| customStrumPlacement | ClientPrefs.customStrumPlacement | Use this with an "if statement" so the player can choose wheter they want your song to change position of strums |
| customSongScripts | ClientPrefs.customSongScripts | Use this so player can choose if they want scripts to run |

## PlayState shortcuts
 | Lua shortcut | To property | Additional Notes |
| ----------------------------------------------------- | --------------------------------|---------------------------- |
| doubleChart | PlayState.doubleChart | Most commonly gonna be used to make your custom scripts compatible with "Play Both Charts" gameplay modifier. Use this with an "if statement"  when your song modifies the strumline. Typically you want to write "if not doubleChart then" or "if not (doubleChart or middleScroll) then", the latter makes sure middleScroll is supported as well
| doubleChartType | PlayState.doubleChartType | Can be used to do something specific when "Both Charts Priority" is set to a specific value
| opponentChart | PlayState.opponentChart | Most commonly gonna be used to make your custom scripts compatible with "Play Opponent Chart" gameplay modifier. In cases where you are hiding the strumline or changing sides you can use this with an "if statement" to have the playfield appear on the right when it's enabled
| opponentIsPlaying | PlayState.opponentIsPlaying | Used for managing character animation and values when doubleChart is enabled. Game will handle this automatically but might as well let people have access to it atleast
| hiddenMode | PlayState.hiddenMode | Can be used to do something specific when "Hidden Mode" is enabled
| mirrorMode | PlayState.mirrorMode | Can be used to do something specific when "Mirror Mode" is enabled
| uiSkinFolder | PlayState.instance.uiSkinFolder | Loads a specific folder for the UI skin, will cause crash if not used properly or assets are missing

## Unnecessary shortcuts
Here's stuff you should modify with setProperty basically. 

But we provide direct access in case you're a genius or something, not sure how you can use this so that's why I call them "unnecessary".
 | Lua shortcut | To property | Additional Notes |
| ----------------------------------------------------- | --------------------------------|---------------------------- |
| bulletNoteHit | PlayState.instance.bulletNoteHit | Direct access to the Bullet Note Sound |
| judgeCounterTxt | PlayState.instance.judgeCounterTxt | Direct access to the Judgement Counter Text |
| hiddenPlayfield | PlayState.instance.hiddenPlayfield | Direct access to the Hidden Playfield Sprite |
| hiddenPlayfieldOpponent | PlayState.instance.hiddenPlayfieldOpponent | Direct access to the Hidden Playfield Sprite (Opponent) |
| laneUnderlay | PlayState.instance.laneUnderlay | Direct access to the Underlay Sprite |
| laneUnderlayOpponent | PlayState.instance.laneUnderlayOpponent | Direct access to the Underlay Sprite (Opponent) |

