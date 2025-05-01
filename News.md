On May 1, 2025, Koixauy finally logged into his Github account!

Due to the approaching high school entrance examination, the heavy academic pressure, and the need to prepare for the programming competition, I hardly have any time to update this engine anymore. The work of updating the engine is fraught with difficulties. The wonderful ideas in my mind are not so easy to implement with code. But I have indeed made some progress. Here is the work I have completed so far:
- Installed httpdll and draggerdll, which currently have no practical application in the engine.
- Added the function that the board will only move after it touches the player.
- Added the setting item for the save mode. You can set the shooting save, touch save or key save, and you can set the mode and save key for each save individually. In the key mode, the default save key is S, and it can be changed in the settings menu at any time.
- Added the function of highlighting the prompt when the key setting is repeated.
- Added the script game_initialize_fonts to uniformly import fonts from the game folder Data\Font, and deleted all built-in font resources. All the code for drawing text now uses FoxWriting instead.
- The parameter font of otype_text must currently be set to the global variable font index set in game_initialize_fonts. At the same time, the size, bold, italic, and stroke parameters are deprecated, and the spd parameter will now be set to 0.6 by default.
- Changed some text prompts to Chinese.
- Set the shroud of all block objects with the sprite as sblock1 to sblock to prevent judgment errors.
- Fixed the bug that if the function of keeping the bow tie when dying is turned on, and the bow tie is not destroyed when respawning, the bow tie cannot be displayed after respawning.
- Fixed the bug that the kid was repeatedly created multiple times.
- Fixed the bug that it could not move normally with the board in the case of anti-gravity.
- Fixed the bug that oblock_push was difficult to be pushed and was not compatible with the conveyor belt.
- Fixed the bug that the movement direction of the conveyor belt would be opposite to the displayed direction in the case of inverted gravity.
- Fixed the bug that the kid's body would be invisible when respawning from the mcube room to the normal room by pressing R.

Please believe that one day in the future, I will definitely release a complete new version that will amaze everyone.\
The other games I made will also be completed one after another. Please keep looking forward to them (although it will be difficult to achieve in the short term).\
I have already cloned this repository on Gitee, and you can check it out, but there is no release version.

I wish you all the best! And may everyone succeed in the high school entrance examination! 