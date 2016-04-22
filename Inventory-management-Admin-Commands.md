The following are Admin only commands for inventory management:<br/>
<br/>

<b>Command: `/countobjects`</b><br/>
Counts number of in game floating objects and bodies.<br/>
<br/>

<b>Command: `/collectobjects {range}`</b><br/>
Teleports any floating objects in {range} of the player or spectator view.<br/>
This is good for collecting any loose ore, debris or components floating around.<br/>
If you have many floating objects, they will be teleported progressively to prevent them from stacking into the same space, to prevent them from getting stuck and from overwhelming a collector.<br/>
<br/>

<b>Command: `/delobjects {range}`</b><br/>
Deletes any floating objects and backpacks in {range} of the player or spectator view.<br/>
<br/>

<b>Command: `/pullobjects {range} {speed}`</b><br/>
Draws any floating objects and bodies in {range} to the player or spectator view at specified {speed}. A negative speed will push objects away. A zero speed will stop objects.<br/>
<br/>

<b>Command: `/drop {type name|name} {amount}`</b><br/>
Drop a specified item (ore, ingot, or item), {name}, {amount}.<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.<br/>
Examples:<br/>
`/drop ore gold 98.12`<br/>
`/drop steel plate 25`<br/>
`/drop 200mm 10`<br/>
<br/>

<b>Command: `/invadd {type name|name} {amount}`</b><br/>
Adds a specified item to your inventory (ore, ingot, or item), {name}, {amount}.<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.<br/>
Examples:<br/>
`/invadd ore gold 98.12`<br/>
`/invadd steel plate 25`<br/>
`/invadd 200mm 10`<br/>
<br/>

<b>Command: `/invins {type name|name} {amount}`</b><br/>
Adds a specified item to the targeted player, backpack, cube in your crosshairs (ore, ingot, or item), {name}, {amount}.<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.<br/>
Examples:<br/>
`/invinsert ore gold 98.12`<br/>
`/invins steel plate 25`<br/>
`/invinsert ice 100000`<br/>
`/invins radio 120`<br/>
`/invins 200mm 250`<br/>
<br/>

<b>Command: `/invclear {#}`</b><br/>
All inventory of the specified {#} player will be deleted.<br/>
This is good for either dumping your own inventory because you are creating a scenario and don't want to drop it in space, or you have a player on a server who is trolling other players with weapons, grinders. You can delete all their inventory without having to hurt the player more directly.<br/>
This can be used in conjunction with the `/status` command to provide a hotlist number for the specifc player.<br/>
Examples:<br/>
`/invclear Screaming Angels`<br/>
`/status`<br/>
`/invclear #3`<br/>