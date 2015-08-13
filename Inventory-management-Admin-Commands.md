The following are Admin only commands for inventory management:
<table>
<tr><td><b>/countobjects</b></td><td>Counts number of in game floating objects and bodies.</td></tr>
<tr><td><b>/collectobjects {range}</b></td><td>Teleports any floating objects in {range} of the player to player's location.</td></tr>
<tr><td><b>/pullobjects {range} {speed}</b></td><td>Draws any floating objects and bodies in {range} to the player at specified {speed}. A negative speed will push objects. A zero speed will stop objects.</td></tr>
<tr><td><b>/drop {type name|name} {amount}</b></td><td>Drop a specified item (ore, ingot, or item), {name}, {amount}.<br/>
ie, "ore gold 98.12", "steel plate 25", "200mm 10".<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.</td></tr>
<tr><td><b>/invadd {type name|name} {amount}</b></td><td>Adds a specified item to your inventory (ore, ingot, or item), {name}, {amount}.<br/>
ie, "ore gold 98.12", "steel plate 25", "200mm 10".<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.</td></tr>
<tr><td><b>/invins {type name|name} {amount}</b></td><td>Adds a specified item to the targeted cube in your crosshairs (ore, ingot, or item), {name}, {amount}.<br/>
ie, "ore gold 98.12", "steel plate 25", "200mm 10".<br/>
Partial names are acceptable as long as they are unique.<br/>
Other languages work if set before loading world.<br/>
<br/>
Examples:<br/>
/invinsert ice 100000<br/>
/invins radio 120<br/>
/invins 200mm 250</td></tr>
<tr><td><b>/invclear {#}</b></td><td>The specified {#} player is cleared of all inventory.</td></tr>
</table>