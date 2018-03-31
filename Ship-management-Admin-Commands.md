The following are Admin only commands for ship management:<br/>
<br/>

<b>Command: `/builtBy {Player|B#}`</b><br/>
Sets the BuiltBy of the targeted ship to the specified player or bot.<br/>
Use the `/status` or `/listbots` commands for players or NPCs.<br/>
<b>Note:</b><br/>
* You cannot change the /BuiltBy if it is blank. It may be blank if you have an older save game before the BuiltBy tag was added to support player block limits.<br/>
* You can only change the BuiltBy from one NPC/Player to another NPC/Player.<br/>
* The BuiltBy may not show correctly on the Welder/Grinder display on dedicated servers after changing it. It is only a UI issue with the game. The Info panel will show the correct information. Disconnecting and reconnecting to the server will show the correct BuiltBy name in the Grinder/Welder display.
<br/>

<b>Command: `/listprefabs {filter}`</b><br/>
List ships in the Prefabs.<br/>
Optional {filter} to refine your search by name.<br/>
<br/>

<b>Command: `/addprefab {#}`</b><br/>
Add the specified {#} prefab. Spawns the specified prefab ship directly in front of player.<br/>
<br/>

<b>Command: `/addwireframe {#}`</b><br/>
Add the specified {#} prefab as an un-built ship. Spawns the specified a ship 2m directly in front of player.<br/>
<br/>

<b>Command: `/adddrone {#}` or `/addpirate {#}`</b><br/>
Add the specified {#} prefab as a pirate owned and controlled ship. Spawns the specified a ship 2m directly in front of player. If the prefab is configured with a programmable block and timer, these will run any logic.<br/>
example: `/adddrone assailant_mk.1`<br/>
<br/>

<b>Command: `/cuberenumber <name>`</b><br/>
Renumbers the custom names of terminal blocks. Use '*' for wildcards.<br/>
<br/>

<b>Command: `/cuberename <name>`</b><br/>
Renames and renumbers the custom names of terminal blocks back to their original. Use '*' for wildcards.<br/>
<br/>

<b>Command: `/deleteship {#}`</b> or <b>`/delship {#}`</b><br/>
Deletes the specified {#} ship, or the ship in the player crosshairs.<br/>
Examples:<br/>
`/deleteship Largeship 1234` &nbsp; will delete the ship by that name.<br/>
`/deleteship` &nbsp; will delete the targeted ship.<br/>
`/deleteship #23` &nbsp; will delete the 23rd ship in the <a href="Hotlists">Hotlist</a> created by using `/listships`<br/>
`/deleteship **` &nbsp; will delete all ships in the <a href="Hotlists">Hotlist</a> created by using `/listships`. You would filter your hotlist until it showed only the items you wanted, ie., `/listships container` followed by `/delship **`<br/>
<br/>

<b>Command: `/destructible On|Off {#}`</b> or <b>`/destruct On|Off {#}`</b><br/>
Set the specified {#} ship as destructible or indestructible, or the ship targeted in the player crosshairs. Ship will be removed and regenerated to apply the setting.<br/>
<b>Note:</b> This command does appear to have issues if you have connected subgrids, like rotors, pistons and wheels.<br/>
Examples:<br/>
`/destruct On #1234`<br/>
`/destruct off`<br/>
`/destruct off largeship 4867`<br/>
<br/>

<b>~~Command: `/pasteprefab {#}`~~</b><br/>
~~Pastes the specified {#} prefab from clipboard (Works only in Creative mode, ignores disabled Copy/Paste.)~~<br/>
<br/>

<b>Command: `/listships {filter}`</b><br/>
List in-game ships/stations.<br/>
Optional {filter} to refine your search by ship name or antenna/beacon name.<br/>
This command generates a <a href="Hotlists">Hotlist</a> which can be used by other commands.<br/>
The entire list of ships that is returned is also accessible as a hotlist as "**".<br/>
<br/>

<b>Command: `/elistships {filter}`</b><br/>
List in-game ships/stations, position and distance.<br/>
Optional {filter} to refine your search by ship name or antenna/beacon name.<br/>
This command generates a <a href="Hotlists">Hotlist</a> which can be used by other commands.<br/>
The entire list of ships that is returned is also accessible as a hotlist as "**".<br/>
<br/>

<b>Command: `/stop {#}`</b><br/>
Stops the specified {#} ship. Turns on dampeners, and initiates thrusters. Unpowered ships will also stop. Includes attached rotors and pistons!<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/off {#}`</b><br/>
Turns off all reactor and battery power in the specified {#} ship.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/on {#}`</b><br/>
Turns on all reactor and battery power in the specified {#} ship.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/claim {#}`</b><br/>
Claims ownership of the {#} specified ship. All own-able blocks are transferred to you.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/repair {#}`</b><br/>
Repairs the specified <#> <a href="Hotlists">Hotlist</a> or targeted ship. Does not replace missing components.<br/>
<br/>

<b>Command: `/revoke {#}`</b><br/>
Removes ownership of all cubes in specified {#} ship.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/share{#}`</b><br/>
Share ownership of the <#> specified ship to All, without removing the original owner.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/scaledown {#}`</b><br/>
Converts a large ship into a small ship, also converts all cubes to small.<br/>
Cubes that do not have a match will be removed.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
Note, this is still in progress and some cubes do not have a correct rotation. Subgrids are not supported as yet (wheels, rotors, pistons).<br/>
<br/>

<b>Command: `/scaleup {#}`</b><br/>
Converts a small ship into a large ship, also converts all cubes to large.<br/>
Cubes that do not have a match will be removed.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
Note, this is still in progress and some cubes do not have a correct rotation.<br/>
Subgrids are not supported as yet (wheels, rotors, pistons).<br/>
<br/>

<b>Command: `/switch [power] [prod] [prog] [proj] [sens] [spot] [timer] [weapon] on/off`</b><br/>
Turns globally on/off the selected systems, including of any of following; Power, Production, Programmable Block, Projector, Sensor, Spot lights, Timer, Weapons.<br/>
Examples:<br/>
`/switch project off`<br/>
`/switch progr timer off`<br/>
`/switch weap off`<br/>
<br/>

<b>Command: `/tostation {#}`</b><br/>
Converted the {#} ship into a static station.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>

<b>Command: `/toship {#}`</b><br/>
Converted the {#} station into a ship.<br/>
Works on a specific {#} <a href="Hotlists">Hotlist</a> ship, or the targeted ship in the player crosshairs.<br/>
<br/>


<b>Command: `/mirror <red> <green> <blue>`</b><br/>
Will mirror the cubes of the targeted ship grid.<br/>
The targeted ship grid must have a symmetry plane defined using the `N` and `M` keys, that will appear as a red, green or blue planes.<br/>
The symmetry does not have to be turned on when `/mirror` is used.<br/>
If multiple symmetry planes have been defined, you can mirror a single axis by specifying the color of the plane. See the examples below.<br/>
Note, that while existing blocks are checked on the targeted grid, no checks are made for any other grid including subgrids that may overlap the grid. Clang will occur if there is another grid in the way.<br/>
Also, this command is not fully supported on Dedicated Server. If you run the command, you will have to leave and rejoin the server to see the results. This bug has been logged with Keen.<br/>
Examples:<br/>
`/mirror`<br/>
`/mirror red`<br/>
`/mirror g`<br/>
`/mirror r b`<br/>
<br/>
<br/>
