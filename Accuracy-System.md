# Introduction
Rhythm Engine comes with two accuracy systems. "Psych Engine" and "Etterna".

We also have one additional judgement rating: **"Perfect Sick"**, this is the same as a regular **"Sick"** but it awards more points.

Basically **"Perfect Sick"** is equal to **_"Marvelous"_** from **_StepMania/Etterna_** or **_"Rainbow 300"_** from **_osu!_**

![](https://github.com/MeguminBOT/Rhythm-Engine-Wiki/blob/main/rhythmWiki/Accuracy%20System%20Options.png)

## Psych Engine
The Psych Engine accuracy system is linear and simple, which basically means that the amount of accuracy you lose on judgement ratings below "sick" is always the same.

This system works well for casual players, but it's not a very accurate way to measure their actual skill.

Values for this are the following:
| Judgement | Score Value | Accuracy Value | Timing Window
| --------- | --------- | --------- | --------- |
| Perfect Sick | 350 | 100% | 0-22 MS
| Sick | 300 | 100% | 23-45 MS
| Good | 200 | 70% | 46-90 MS
| Bad | 100 | 40% | 91-135 MS
| Shit | 50 | 20% | 136-166 MS


## Etterna
The Etterna accuracy system is dynamic and is powered by the "Wife3" system.

_This is the same as "Complex Accuracy" in Kade Engine. In-fact we ported the code from Kade Engine even and then tweaked values to latest changes to wife3._

And we added an additional option that tweaks how complex the calculations of the Wife3 system should be.

Wife3 scoring system aims to provide a more accurate evaluation of a player's performance by considering both timing accuracy and consistency.

It rewards players who maintain a steady timing and penalizes those who have erratic or inconsistent inputs.

## Accuracy Complexity Level Option
This works only when the accuracy system is set to "Etterna".

By default we've set the complexity level to "Normal". 

This option can be changed to High if you want the most accurate accuracy calculations.

### Normal
Normal is essentially a mix between Psych Engine's and Etterna's modes.

We've applied a linear value to **"Perfect Sick"** and **"Sick"** judgements.

This means any hits between **0-45ms** is worth _**"100%"**_ no matter what.

While the rest of the judgement ratings are using standard Wife3 values.

### High
High is fully fledged Wife3 accuracy calculations.

Simply hitting **"Perfect Sick"** isn't enough to get the full accuracy value.

Here full points are awarded when hit between **0-5ms**. 

This would mean that 6ms is worth somewhere around _**"99.976%"**_ out of _**"100%"**_.
Check out this [Google Docs Spreadsheet](https://docs.google.com/spreadsheets/d/1syi5aN6sTiDA2Bs_lzZjsLQ1yCEhxl5EnAd6EsD6cF4/edit#gid=625651935) for more in-depth information.

 



