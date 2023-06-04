# Introduction
Here we're listing some code that we have used for various mods to make it work with our various toggles and options.

## Player on the left side
This code does the following:
* Fully toggleable.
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
			setProperty('iconP1.x', iconP1Modifier - 110) -- Tweak this value if icons are too close or far from each other.
			setProperty('iconP1.origin.x', 240)
			setProperty('iconP1.flipX', true)
			setProperty('iconP2.x', iconP2Modifier + 110) -- Tweak this value if icons are too close or far from each other.
			setProperty('iconP2.origin.x', - 100)
			setProperty('iconP2.flipX', true)
			setProperty('healthBar.flipX', true)
		else
			iconP1Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * getProperty('healthBar.percent') * 0.01) + (150 * getProperty('iconP1.scale.x') - 150) / 2 - 26)
			iconP2Modifier = getProperty('healthBar.x') + ((getProperty('healthBar.width') * getProperty('healthBar.percent') * 0.01) - (150 * getProperty('iconP2.scale.x')) / 2 - 26 * 2)
			setProperty('iconP1.x', iconP1Modifier - 110) -- Tweak this value if icons are too close or far from each other.
			setProperty('iconP1.origin.x', 240)
			setProperty('iconP1.flipX', true)
			setProperty('iconP2.x', iconP2Modifier + 110) -- Tweak this value if icons are too close or far from each other.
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

## Animated Icon
This code does the following:
* Fully toggleable.
* Adds an animated icon.
* Fixes to work with "Static HUD".

````Lua
function onCreate()
	-- Create animated icon sprite for opponent.
	if not (lowQuality or hideIcons) then
		precacheImage('icons/NEW_ABOMINATION_HYPNO_ICON')
		makeAnimatedLuaSprite('AnimatedIcon', 'icons/FILENAME', getProperty('iconP2.x'), getProperty('iconP2.y'))
		addAnimationByPrefix('AnimatedIcon', 'anim', 'ANIMATION NAME IN XML', 24, false)
		setProperty('AnimatedIcon.visible', true)
		setObjectOrder('AnimatedIcon', getObjectOrder('iconP1') + 1)
		addLuaSprite('AnimatedIcon', false)
		if staticHUD then
			setObjectCamera('AnimatedIcon', 'camStatic')
		else
			setObjectCamera('AnimatedIcon', 'camHUD')
		end
		playAnim('AnimatedIcon', 'anim', true); -- If animation doesn't play, then try moving this to onCreatePost or onUpdate instead.
	end
end

function onCreatePost()
	-- Hide the original opponent icon.
	setProperty('iconP2.visible', false)
end
````
If you want to add animated icon for player, then replace the makeAnimatedLuaSprite and setObjectOrder lines with:

`makeAnimatedLuaSprite('AnimatedIcon', 'icons/FILENAME', getProperty('iconP1.x'), getProperty('iconP1.y'))`

`setObjectOrder('AnimatedIcon', getObjectOrder('iconP2') - 1)`

Also change the setProperty line under the onCreatePost function to
`setProperty('iconP1.visible', false)`


