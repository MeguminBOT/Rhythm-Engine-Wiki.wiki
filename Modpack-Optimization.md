# Custom Noteskin and UI Skin
## Introduction
If your mod uses a custom note skin and ui skin. You will need to make a couple of new folders inside `yourmodpack/images`.
### Standard Assets

Make the following folders so the path ends up being:

`yourmodpack/images/noteskins/default/base`, in here you can put your image and xml file for `NOTE_assets` & `noteSplashes`.
![](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/re_noteskins.png)

`yourmodpack/images/uiskins/default/base`, in here you put the images for the UI, make sure you make a recolored variant of the `Sick` sprite and name it `perfect`
![](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/re_uiskins.png)

### Pixel assets
Same thing for pixel skins apply but instead of base, we use a folder called pixel:
`yourmodpack/images/uiskins/default/pixel` & `yourmodpack/images/noteskins/default/pixel`, 

**make sure to remove the -pixel suffix from your images as they aren't needed in Rhythm Engine.** 

**if you have custom notes that support pixel sprites, they need to go inside the pixels folder too!**

Go check the assets/shared/images/noteskins/default/pixel if you don't get what I mean.

If you've done this correctly, then having the Default UI Skin and Note Skin set in options will load your custom skins on your modpacks songs.

# Tweak your Lua Scripts
## Introduction
Using Lua, you can make your modpacks work with all the option toggles and other things available in Rhythm engine:

Most important LUA vars for optimizing your mod for Rhythm Engine:
 | Lua shortcut | To property |
| ----------------------------------------------------- | ------------------------------------------------------------ |
 | customNoteSound | ClientPrefs.customNoteSound | 
 | customSoundEvent | ClientPrefs.customSoundEvent | 
 | customMechanicEvent | ClientPrefs.customMechanicEvent | 
 | customStrumPlacement | ClientPrefs.customStrumPlacement | 
 | customSongScripts | ClientPrefs.customSongScripts |
 | hideIcons | ClientPrefs.hideIcons |
 | doubleChart | Playstate.doubleChart |
 | doubleChartType | PlayState.doubleChartType |
 | opponentChart | PlayState.opponentChart |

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

# Tweak your chart Events
## Introduction
There are some values that will differ from Psych Engine here as we don't define some things the same. 

### Change Character Event
Biggest difference here is the fact the values 0,1,2 seems to be buggy, instead use `Dad, BF, GF`. This is case sensitive, so make sure you write it as shown here.

# Script Templates
## Introduction
Here we're listing some code that we have used for the Hypno's Lullaby Modpack to make it work with our various toggles and options.

### Player on the left side
This code does the following:
* Fully toggleable, can entirely disable the script or just the side swapping.
* Flips the strumline, player is now on the left and opponent on the right.
* Flips the health bar and icons, player is now on the left and opponent on the right.
* Hides the opponent strumline.
* Fixes to work with "Middlescroll", "Play Both Charts" and "Play Opponent Chart".
* Fixes "Lane Underlay" to be shown on the correct side.

````lua
function onCreate()	
	-- Kill the script the player has disabled custom song scripts.
	if not customSongScripts then
		return
		close(true)
	end

function onCreatePost()
	-- Fix Underlay to work properly when playing on the left side.
	if customStrumPlacement and underlay >= 0.1 and not (middlescroll or doubleChart) then
		setProperty('laneUnderlayOpponent.visible', true)
		setProperty('laneUnderlay.visible', false)
	end
end

function onUpdatePost(elapsed)
	-- Healthbar and icon tweaks. Flip horizontally.
	if customStrumPlacement then
		if opponentChart then
			iconP1Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * (100 - getProperty('healthBar.percent')) * 0.01) + (150 * getProperty('iconP1.scale.x')) / 2 - 26 * 2)
			iconP2Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * (100 - getProperty('healthBar.percent')) * 0.01) - (150 * getProperty('iconP2.scale.x') - 150) / 2 - 26)
			setProperty('iconP1.x', iconP1Modifier - 140) -- Tweak this value to change offset off icon position
			setProperty('iconP1.origin.x', 240)
			setProperty('iconP1.flipX', true)
			setProperty('iconP2.x', iconP2Modifier + 10) -- Tweak this value to change offset off icon position
			setProperty('iconP2.origin.x', - 100)
			setProperty('iconP2.flipX', true)
			setProperty('healthBar.flipX', true)
		else
			iconP1Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * getProperty('healthBar.percent') * 0.01) + (150 * getProperty('iconP1.scale.x') - 150) / 2 - 26)
			iconP2Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * getProperty('healthBar.percent') * 0.01) - (150 * getProperty('iconP2.scale.x')) / 2 - 26 * 2)
			setProperty('iconP1.x', iconP1Modifier - 110) -- Tweak this value to change offset off icon position
			setProperty('iconP1.origin.x', 240)
			setProperty('iconP1.flipX', true)
			setProperty('iconP2.x', iconP2Modifier + 110) -- Tweak this value to change offset off icon position
			setProperty('iconP2.origin.x', - 100)
			setProperty('iconP2.flipX', true)
			setProperty('healthBar.flipX', true)
		end
	end

	-- Modify visibility of opponent notes.
	for i = 0,3 do
		if not opponentChart then
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 0)
		elseif opponentChart and middlescroll then
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 0)
		else
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 1)
		end
	end

	-- Modify visibility of player notes.
	for i = 4,7 do
		if not opponentChart then
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 1)
		elseif opponentChart and middlescroll then
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 1)
		else
			setPropertyFromGroup('strumLineNotes', i, 'alpha', 0)
		end
	end

	-- If the player has enabled song specific strumline placements.
	-- Swap Player and Opponent sides. Player is now on the left side unless "Custom Strumline Placement" is disabled in options.
	if customStrumPlacement then
		if not (middlescroll or doubleChart) then
			setPropertyFromGroup('playerStrums', 0, 'x', defaultOpponentStrumX0)
			setPropertyFromGroup('playerStrums', 1, 'x', defaultOpponentStrumX1)
			setPropertyFromGroup('playerStrums', 2, 'x', defaultOpponentStrumX2)
			setPropertyFromGroup('playerStrums', 3, 'x', defaultOpponentStrumX3)
		end
	else
		setPropertyFromGroup('playerStrums', 0, 'x', defaultPlayerStrumX0)
		setPropertyFromGroup('playerStrums', 1, 'x', defaultPlayerStrumX1)
		setPropertyFromGroup('playerStrums', 2, 'x', defaultPlayerStrumX2)
		setPropertyFromGroup('playerStrums', 3, 'x', defaultPlayerStrumX3)
	end
end
````




