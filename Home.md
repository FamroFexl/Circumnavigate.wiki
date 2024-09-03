# Getting Started

# World Creation
When creating a wrapped world, it is important to make sure all your settings are correct.

Either view this video, or follow the instructions below for more detail:\
[![IMAGE ALT TEXT](http://img.youtube.com/vi/bmkUSeLEE7Y/0.jpg)](https://www.youtube.com/watch?v=bmkUSeLEE7Y "Circumnavigate Mod Tutorial")

## Steps
1. Go into the "Create New World" prompt in the "Singleplayer" menu
2. Click on the "World" tab
3. You should see a "Wrap World" setting at the bottom of the list. Click on it.
4. Set the minimum and maximum values for the X and Z axis. Note the [Rules](https://github.com/FamroFexl/Circumnavigate/wiki#rules) below for requirements. For a demo, set the minimums to -16 and the maximums to 16. (Don't change the "Shifted Axis" and "Shift Amount" settings for now)
5. I would recommend turning off all mobs in the game rules since their functionality isn't implemented yet. You can find these settings in the "More" tab under "Game Rules". Turn off all options under "Spawning".

## Rules
**If invalid values are entered, or if these conditions are breached, the "World" -> "Wrap World" toggle will be OFF.**\
\
<ins>**Note that bounds are in chunks.**</ins>
1. The minimum bound and the maximum bound combined cannot be less than 8.
2. The minimum bound cannot be greater than the maximum bound

## Behavior
1. The render distance is limited to the width of the smallest axis bounds. Chunk loading issues would occur if this was not the case.
2. World generation is still vanilla, so world edges aren't seamlessly blended together. However, this functionality should be possible to implement in the future with 4D Simplex Noise.
