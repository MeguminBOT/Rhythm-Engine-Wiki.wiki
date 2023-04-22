# Introduction
Here you can find help. 
Most things from Psych Wiki is applicable here, so if something here's missing, then go check Psych Engine wiki.

# What differs between Rhythm Engine and Psych Engine?
Rhythm Engine is currently more of an extension of Psych Engine, the goal is to move away from most of Psych Engines code but keeping the support for modpacks made for Psych Engine. 

# So what do you offer?
We've extended upon the main areas of the game with quality of life features and other things that most veteran rhythm gamers would appreciate.
The current things we offer:
| Feature | Description |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| Modpack download system | A menu where you can download and automatically install mods (see more info below) |
| Fully Modular Gameplay UI                             | Players can freely change placements of all visible UI elements in Playstate |
| Strumline Offset                                      | Players can move the strumline up and down. Which affects how many notes are visible on the screen |
| "Perfect Sick" rating | Kinda like Marvelous in StepMania or Rainbow 300s in osu!, has a timing window of 22ms or less but awards more points! |
| Wife3 Scoring/Accuracy System | Also known as "Complex Accuracy" ported from Kade Engine, which originally was ported from Etterna. Port-ception! |
| UI and Note Skin System *WIP* | Currently offering 3 pre-set skin variants, will have a fully fledged modular system without needing to rely on spritesheets in the near future with a visual preview in options |
| Hitsound Type System *WIP* | Currently offering 12 pre-set sound variants, pretty sloppily implemented right now but will be updated together with the Note Skin System. |
| Pixel NoteSplashes | Took long enough (credits to: <PLACEHOLDER>) |
| Lane Underlay | Hard to see the notes? Well we offer the Lane Transparency option that's available in Kade Engine! |
| Hide Healthbar icons | Ever wanted to hide the icons without hiding the ENTIRE ui? Now you can! |
| Judgement Counter | Shows how many hits of each rating you got |
| Toggle for disabling Custom Note Sounds** | Don't want custom notes to play custom sounds? Well, you can disable it! |
| Toggle for disabling PlaySound events** | Don't want charts to use sound events? Well, you can disable it! |
| Toggle for disabling Custom Mechanic events** | Just want to play a cool song that has an annoying mechanic you hate? Well, you can disable it! |
| Toggle for disabling Custom Placement of the Strumline** | Don't want charts to move the position of your notes? Well, you can disable it! |
| Toggle for disabling Custom Scripts Entirely** | Disables all scripts that aren't necessary for the chart to function normally |


** = _Requires modpack to implement conditional if statements in LUA_

## Modpack Download System info
The Modpack Download system will be barebones in the beginning, 

only listing packs put together by the dev team (will include all the old "Fat-Ass Mod" packs and covers).

There's text input field where you can put a direct link to a zip which then you can press a button to automatically download and install that zip in the meantime if you don't want to manually install the pack.

### Upgrades in the near future: 
It's planned to support browsing through a database of user submitted modpacks, will probably be moderated with some kind of AI to read through Lua scripts to make sure it's fully taking advantage of our option toggles and such.

### Upgrades in the far future:
Hopefully we can implement browsing the FNF category on Gamebanana aswell in the future.

