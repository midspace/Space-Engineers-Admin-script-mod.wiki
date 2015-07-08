The following are Admin only commands for player management, and are used in conjunction with the <b>/status</b> command:
<table>
<tr><td><b>/eject {#}</b></td><td>The specified {#} player is removed from control of any ship. This includes Remote Control and cockpits, thus ejecting them into space.</td></tr>
<tr><td><b>/slay {#}</b></td><td>Kills the specified {#} player. Instant death in Survival mode. Cannot slay pilots.</td></tr>
<tr><td><b>/smite {#}</b></td><td>Drops meteor on the specified {#} player. Instant death in Survival mode. Cockpits do protect a little, but can become collateral damage.</td></tr>
</table>

<h3>Player griefing</h3>
We are aware that some players online are able to circumvent normal protections in a non modded game like kick and ban, as well as been able to copy and paste ships in a survival game when they shouldn't.
To try and address this, we have created the following commands in our mod to circumvent the changes these griefers have made to their game code.
These should only be used in extreme circumstances.
Currently they are enabled for both dedicated servers and hosted listen servers.
<table>
<tr><td><b>/forcekick {#}</b></td><td>Forces the specified player {#} to disconnect. Only use this if normal kick does not work.</td></tr>
<tr><td><b>/forceban {#}</b></td><td>Forces the specified player {#} to disconnect and bans him. Only use this if normal ban does not work.</td></tr>
<tr><td><b>/pardon {name}</b></td><td>Pardons the specified player {name} if he has been forcebanned.</td></tr>
</table>