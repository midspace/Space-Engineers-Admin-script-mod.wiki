The following are Admin only commands for movement/position management:
<table>
<tr><td><b>/back</b></td><td>Teleports you back to your previous location.</td></tr>
<tr><td><b>/j {Distance}</b></td><td>Jump player or piloted ship +{Distance} forward or -{Distance} Backward. (A simpler version of /to).<br/>
Think of it as a personal FTL drive!</td></tr>
<tr><td><b>/setvector {X} {Y} {Z}</b></td><td>Set player or piloted ship flying on the specified vector {X Y Z}</td></tr>
<tr><td><b>/speed {#}</b></td><td>Set player or piloted ship flying forward at the specified {#} speed m/s. All other vectors are reset. Spin is not reset.</td></tr>
<tr><td><b>/flyto {X} {Y} {Z} {Velocity}</b></td><td>Sends player or piloted ship flying to position {X Y Z} at speed {Velocity}</td></tr>
<tr><td><b>/to {X} {Y} {Z}</b></td><td>Teleport Offset a player or piloted ship, thus moving them by the specified values {X Y Z}.<br/>
-X = Left<br/>
+X = Right<br/>
-Y = Down<br/>
+Y = Up<br/>
-Z = Forward<br/>
+Z = Backward</td></tr><br/>
<tr><td><b>/tp {X} {Y} {Z}<br/>
/tp GPS<br/>
/tp ID<br/>
/tp S####<br/>
/tp C####<br/>
/tp P####<br/>
/tp A####<br/>
/tp {name}</b></td><td>Teleport player or piloted ship safely to the:<br/>
* specified coordinate {X Y Z}.<br/>
* GPS coordinate.<br/>
* Last item identified with /id<br/>
* Ship hotlist number.<br/>
* player Character hotlist number.<br/>
* Planet hotlist number.<br/>
* Asteroid hotlist number.<br/>
* named ship, player, planet, asteroid.<br/>
<br/>
Examples:<br/>
/tp -49483.15 439873.24 30.5 <br/>
/tp GPS:Screaming Angels #1:3.75:-3.75:-11.25:<br/>
/tp "Screaming Angels"<br/>
/tp id<br/>
/tp "Large Ship 4890"</td></tr>
<tr><td><b>/tpx ...</b></td><td>The same as using "/tp ...", except no safety checks are done. You will be teleported to the location determined to be as close as possible.</td></tr>
<tr><td><b>/tps {#}</b></td><td>Teleport player to the specified ship {#}. (does not teleport ship to ship) </td></tr>
<tr><td><b>/tpp {#}</b></td><td>Teleport you to the specified player {#}</td></tr>
<tr><td><b>/tpfav {name}</b></td><td>Teleport player or piloted ship to the previously saved location named {name}.</td></tr>
<tr><td><b>/tpsave {name}</b></td><td>Saves the current position under the {name} for later teleporting to with command /tpfav.
All position information is saved on the Client computer.</td></tr>
<tr><td><b>/tpdel {name}</b></td><td>Delete the previously saved location named {name}.</td></tr>
<tr><td><b>/tplist {filter}</b></td><td>List the current favorite save points. Optional {filter} to refine your search name.</td></tr>
</table>
<br/>
All of these commands include attached rotors, pistons, connectors, and landing gear when teleporting a ship.<br/>
<b>Note, teleporting of stations attached via landing gear may cause issues.</b><br/>
<br/>
It's a good idea to leave your Inertia Dampeners off, as it will try to match your velocity with the target object, so you don't smack into one another if you or the target is already moving.