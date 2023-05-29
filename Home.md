# Introduction
Here you can find help. 
Most things from Psych Wiki is applicable here, so if something here's missing, then go check Psych Engine wiki, as we will only touch upon the things we've added or changes.

# What differs between Rhythm Engine and Psych Engine?
Rhythm Engine is currently more of an extension of Psych Engine, the goal is to move away from most of Psych Engines code but keeping the support for modpacks made for Psych Engine.

It's not intended to replace Psych Engine in any way or form and is more done as a hobby project of mine, while simply adding things that **I** as a rhythm game player with over a decade of experience think are a necessecity or must have.

It's not intended to be used for your hardcoded mods either.

There's also a lot of changes being done to Psych that I really don't like, which is why I am now scrapping "The FatAss Mod" and rebranding it as Rhythm Engine to further support all kinds of mods instead of just our own re-charts.

We will always make sure to have a small text in the left corner of the main menu stating which Psych Engine version the client is based on.
Since credits should still be given where it should!

If you want to use Rhythm Engine as your choice of engine for your modpacks, then feel free to!

## Better performance
We compile the client with Clang instead of MSVC, this has shown a small performance upgrade.

We've optimized a lot on the code as well by rewriting parts of inefficient code while keeping the same functionality.

# So what do you offer?
We've extended upon the main areas of the game with quality of life features and other things that most veteran rhythm gamers would appreciate.
The list here is a bit disorganized but will be cleaner in the future.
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
| MetaData System | Charts will now show always show Song Title, BPM, Scroll Speed and Note Amount(for each key and total) in freeplay menu. |
| Extended MetaData | Also supports showing the following: Artist, Mod, Charter, has Custom Notes, has Custom Mechanics, is Remix and an extra info field for anything you want! |
| Options menu has been categorized better | Everything related to visuals and gameplay is now sorted into categories |
| Quick Access Options in Freeplay | You can change most of the options inside the Freeplay menu without ever needing to enter another menu! |
| More Gameplay Modifiers | Opponent Chart, Both Charts, Hidden Mode, Mirror Mode and more to come! |
| Anti-Crash Systems | No more crashing when the game tries to load something that doesnt exist due to misspelling or forgotten files! |
| Character Editor: Quick Anim Preview | You can quick preview Sing and Idle Animations by using 1/2/3/4/5 on the keyboard. |
| Character Editor: BF and GF Templates | Now instead of only having a Dad template, you also have a BF and GF template. |
| Chart Editor Upgrades | Shows total amount of notes placed and of course, has a metadata tab for your charts!

'*' = _Requires modpack to update or re-save charts with the info added._

'**' = _Requires modpack to implement conditional if statements in LUA_

This is just the beginning of the things I've planned.
There will be more gameplay modifiers, better versions of the current features, overhauls to the overall code (especially in the optimization area)

## Modpack Download System info
The Modpack Download system will be barebones in the beginning, 

only listing packs put together by the dev team (will include all the old "Fat-Ass Mod" packs and covers).

### Upgrades in the near future: 
It's planned to support browsing through a database of user submitted modpacks, will probably be moderated with some kind of AI to read through Lua scripts to make sure it's fully taking advantage of our option toggles and such.

### Upgrades in the far future:
Hopefully we can implement browsing the FNF category on Gamebanana aswell in the future.


## UI / Note skin system
Will have 3 pre-set skin options and a 4th named "custom" for the time being where the user can put their own 

### Upgrades in the near future: 
Support adding skins directly into the mods folder and having them appear as new entries in the options menu.

Remove the usage of spritesheets for notes, instead take an approach like osu! skin system does.

This will make it easier to make custom skins without needing to generate spritesheets.
Notes then are separated into individual sprites and adding animation support through numbering of images like: strumanimation-1, strumanimation-2.

Will of course support spritesheets too. 
Skins will have a config file where you can set which system the skin type uses.

# Where's the source code?
The source code will be released on a "previous version" basis, so when the first version of Rhythm Engine releases, you'll have to wait until the next version is released, then the first version of the source will be public.

Note that some parts of the code will not be open source.

