_This article is a work-in-progress. More information will be added as I have time_
# Terminology
The term _TAS spit_ gets thrown around a lot in the KDL speedrunning community to refer to a few different things. For clarity, this guide will use the following terminology.
* **TAS spit:** A glitch in Kirby's Dream Land where Kirby's swallowing animation is played after Kirby has spit an object.
* **Instant action:** A glitch that allows Kirby to instantly spit an inhaled object under certain circumstances. Normally, Kirby has to wait 8 frames after inhaling an object to spit it out.

# How Do Instant Actions Work?
Under most circumstances, Kirby must wait 8 frames after inhaling an object to be able to spit it out. However, in some cases Kirby can immediately spit out an inhaled object, as long as he is close to the object:
* After swallowing an object
* After performing a TAS spit
* Upon entering the King Dedede fight.

## Technical explanation
The third rightmost bit at the RAM address `0xD094` (the '4' bit, or 00000100) determines whether Kirby is able to spit. Normally, this bit is set 8 frames after Kirby inhales an object, and is cleared when Kirby spits out said object, or when Kirby floats. However, when Kirby swallows (or performs a TAS spit), this bit is not cleared. In addition, the game also sets this bit upon entering King Dedede's fight.

# How to Perform a TAS Spit
[Watch a video tutorial on YouTube](https://www.youtube.com/watch?v=I93kmRXCayI)
* Inhale an enemy
* Press B to spit, along with forward and down.
* Kirby will spit out the enemy and also make a swallowing animation.


