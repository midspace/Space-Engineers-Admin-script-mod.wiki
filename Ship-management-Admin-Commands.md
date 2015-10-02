The following are Admin only commands for ship management:
<table>
<tr><td><b>/listprefabs {filter}</b></td><td>List ships in the Prefabs. Optional {filter} to refine your search by name.</td></tr>
<tr><td><b>/addprefab {#}</b></td><td>Add the specified {#} prefab. Spawns the specified prefab ship directly in front of player.</td></tr>
<tr><td><b>/addwireframe {#}</b></td><td>Add the specified {#} prefab as an un-built ship. Spawns the specified a ship 2m directly in front of player.</td></tr>
<tr><td><b>/deleteship {#}</b></td><td>Deletes the specified {#} ship, or the ship in the player crosshairs.<br/>
<br/>
Examples:<br/>
/deleteship Largeship 1234<br/>
/deleteship<br/>
/deleteship #23</td></tr>
<tr><td><b>/destructable On|Off {#}<br/>
or<br/>
/destruct On|Off {#}</b></td><td>Set the specified {#} ship as destructible or indestructible, or the ship targeted in the player crosshairs. Ship will be removed and regenerated to apply the setting.<br/>
<br/>
Examples:<br/>
/destruct On #1234<br/>
/destruct off<br/>
/destruct off largeship 4867</td></tr>
<tr><td><b>/pasteprefab {#}</b></td><td>Pastes the specified {#} prefab from clipboard (Works only in Creative mode, ignores disabled Copy/Paste.)</td></tr>
<tr><td><b>/listships {filter}</b></td><td>List in-game ships/stations. Optional {filter} to refine your search by ship name or antenna/beacon name.</td></tr>
<tr><td><b>/elistships {filter}</b></td><td>List in-game ships/stations, position and distance. Optional {filter} to refine your search by ship name or antenna/beacon name.</td></tr>
<tr><td><b>/stop {#}</b></td><td>Stops the specified {#} ship. Turns on dampeners, and initiates thrusters. Unpowered ships will also stop.Includes attached rotors and pistons!</td></tr>
<tr><td><b>/off {#}</b></td><td>Turns off all reactor and battery power in the specified {#} ship.</td></tr>
<tr><td><b>/on {#}</b></td><td>Turns on all reactor and battery power in the specified {#} ship.</td></tr>
<tr><td><b>/claim {#}</b></td><td>Claims ownership of the {#} specified ship. All own-able blocks are transferred to you.</td></tr>
<tr><td><b>/revoke {#}</b></td><td>Removes ownership of all cubes in specified {#} ship.</td></tr>
<tr><td><b>/scaledown {#}</b></td><td>Converts a large ship into a small ship, also converts all cubes to small.
Cubes that do not have a match will be removed.<br/>
Note, this is still in progress and some cubes do not have a correct rotation. Subgrids are not supported as yet (wheels, rotors, pistons).</td></tr>
<tr><td><b>/scaleup {#}</b></td><td>Converts a small ship into a large ship, also converts all cubes to large.<br/>
Cubes that do not have a match will be removed.<br/>
Note, this is still in progress and some cubes do not have a correct rotation.<br/>
Subgrids are not supported as yet (wheels, rotors, pistons).</td></tr>
<tr><td><b>/switch [power] [prod] [prog] [proj] [sens] [spot] [timer] [weapon] on/off</b></td><td>Turns globally on/off the selected systems, including of any of following; Power, Production, Programmable Block, Projector, Sensor, Spot lights, Timer, Weapons.<br/>
<br/>
Examples:<br/>
/switch project off<br/>
/switch progr timer off<br/>
/switch weap off</td></tr>
</table>