using Lua, you can make your modpacks work with all the option toggles and other things available in Rhythm engine:

Most important LUA vars for optimizing your mod for Rhythm Engine:
 | Lua shortcut | To property |
| ----------------------------------------------------- | ------------------------------------------------------------ |
 | customNoteSound | ClientPrefs.customNoteSound | 
 | customSoundEvent | ClientPrefs.customSoundEvent | 
 | customMechanicEvent | ClientPrefs.customMechanicEvent | 
 | customStrumPlacement | ClientPrefs.customStrumPlacement | 
 | customSongScripts | ClientPrefs.customSongScripts |

You can put these inside your lua scripts, events or notes to make certain things only trigger when the corresponding toggle is enabled.

### Example 1: Prevent script from running if the player has chosen to disable all scripts:
````lua
function onCreate()
    if not customSongScripts then --Kill the script the player has disabled custom scripts.
        return
        close(true);
    end
end
````

### Example 2: Prevent changing the X postion of the strumline and notes.
````lua
function onCreatePost()
    if customStrumPlacement then --If the player has enabled song specific strumline placements
        setPropertyFromGroup('playerStrums', 0, 'x', defaultOpponentStrumX0)
        setPropertyFromGroup('playerStrums', 1, 'x', defaultOpponentStrumX1)
        setPropertyFromGroup('playerStrums', 2, 'x', defaultOpponentStrumX2)
        setPropertyFromGroup('playerStrums', 3, 'x', defaultOpponentStrumX3)
    elseif not customStrumPlacement then --If the player has disabled song specific strumline placements
        setPropertyFromGroup('playerStrums', 0, 'x', defaultPlayerStrumX0)
        setPropertyFromGroup('playerStrums', 1, 'x', defaultPlayerStrumX1)
        setPropertyFromGroup('playerStrums', 2, 'x', defaultPlayerStrumX2)
        setPropertyFromGroup('playerStrums', 3, 'x', defaultPlayerStrumX3)
    end
end
````

### Example 3: Prevent Note Script from playing sound
````lua
function goodNoteHit(id, direction, noteType, isSustainNote)
    if noteType == 'Glitch' then
        setProperty('health', getProperty('health')-0.3);
        characterPlayAnim('boyfriend', 'hurt', true);
        if customNoteSound then
            playSound('glitchhit', 1);
        end
    end
end
````




