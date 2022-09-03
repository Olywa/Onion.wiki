
## Troubleshooting Guide

The following table will provide quick answers to some common problems. 

<body link="#0563C1" vlink="#954F72">

| Category | Problem | Solution | Additional Info |
| ------- | ------- | ------- | ------- |
| Games | I have added new games to my SD but they are not shown in the game list | You will need to refresh your roms. From the ‘Consoles’ menu, highlight the system and hold Menu Button->Refresh All Roms | Ensure you have placed your roms in the correct rom folders: https://github.com/OnionUI/Onion/wiki/2.-Emulators-and-Ports |
| Games | I have created a miyoogamelist.xml but no games are shown | After adding the miyoogamelist.xml you will need to refresh your roms (as above) to parse it. If the list is still not being used, ensure that the extlist in the `Emu/<systemname>/config.json` is populated with the appropriate rom extensions (i.e. "extlist":"zip\|ZIP") | https://github.com/OnionUI/Onion/wiki/3.-Frequently-Asked-Questions-(FAQ)#how-do-i-enable-the-use-of-a-gamelistxml | 
| RetroArch | Why are my changes to RetroArch settings not saved? | When you make changes in retroarch you must apply these using ‘Overrides’ for them to take effect. To do this, open the game and press Menu+Select to go into the RA menu. Then, after making your changes, go to Quick Menu>Overrides and save either game overrides (for that one game), core overrides (for all games played by this core) or content overrides (for all roms in the same folder). |  https://docs.libretro.com/guides/overrides/ | 
| RetroArch | How can I remap game controls | Open the game and press Menu+Select to go into the RA menu. Choose Quick Menu>Controls>Port 1 Controls, make the control changes you desire and then press B to go back one level, and go to Manage Remap Files>Save Game Remap File (for just this game) or Save Core Remap File (for everything the core plays) or Save Content (for everything in the same Rom folder) | link to retrobreeze vid? |
| RetroArch | How can I disable auto Save States | You can disable auto loading of save states in the retroarch menus on a per game (or per system) basis if needed. Open the game and press Menu+Select to go into RA menu then Press b to go back one level. Go to setting > saving > load state automatically (turn it off). Press b twice. Go to quick menu > overrides > save game overrides. If you wanted this applied across the whole of the specific console/system of that game, chose content overrides instead of game overrides | documentation? |
| Saving | How can I add game saves | You can copy game save files from another device or emulator for use in OnionOS. * Save files should be in `.srm` format, named identically to the rom and are case sensitive. Note that `.sav` files can be renamed to `.srm`, other formats may require a conversion tool. * To add your saves to OnionOS just copy your individual save files into the correct emulator folder in: `Saves/CurrentProfile/saves/[CORENAME]`
* If you have already launched the game prior to adding your saves then you will also need to go to the `Saves/CurrentProfile/states/[CORENAME]` folder ...and delete any savestates here for the same game(s) in order for your newly added game saves to be recognised. `[CORENAME]` = the name of the core for the particular emulator or system 'core', the save file(s) relates to | You may need to delete any existing save states for the new save to be recognised |
| Saving | How can I delete Save States | Save States are stored inside \Saves\CurrentProfile\states\<corename>\ | Notes? |
| Boot | I am stuck in a black screen on every boot – how can I get back into Onion? | If you launched a rom or a file that is incompatible with the core, it can lead to a black screen. Onions auto-resume feature can lead to you returning to this black screen on each boot. If you hold the power button for 10+ seconds it should break you out of this behaviour and return you to MainUI | Alternatively, to disable the next autostart, insert your SD card into your PC and delete the file cmd_to_run.sh inside the .tmp_update/ folder | 




</body>
</html>
</details>


