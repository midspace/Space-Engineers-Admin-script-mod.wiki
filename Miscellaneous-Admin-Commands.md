The following are Admin only commands for miscellaneous management:<br/>
<br/>

<b>Command: `/id`</b><br/>
Identifies the name of the object the player cross-hairs are over, and provides basic details including mass, center mass position, cubes, etc.<br/>
This includes ships, asteroids, and planets.<br/>
<br/>

<b>Command: `/detail`</b><br/>
Provides more detailed information than /id on the object the player is looking at, which can take longer to provide.<br/>
Currently more detail is only supplied with asteroids.<br/>
<br/>

<b>Command: `/invisible {on|off}`</b><br/>
Turns invisible mode on or off for you only. Other players will still see your shadow, chest thrusters, and held weapons. Automated weapons will still target you.<br/>
<br/>

<b>Command: `/god {on|off}`</b><br/>
Turns god mode on or off.<br/>
<br/>

<b>Command: `/bomb`</b><br/>
Throws a warhead in the direction you face.<br/>
<br/>

<b>Command: `/meteor`</b><br/>
Throws a meteor in the direction the player faces.<br/>
<br/>

<b>Command: `/save {server/local} [customSaveName]`</b><br/>
Saves the active game on the server or to the local computer. This is useful if you need to make a backup of your dedicated server.<br/>
Optionally you can save the world as [customSaveName]. Please note that the world might not appear in the 'Load World' screen if saved locally.<br/>
Examples:<br/>
`/save l`<br/>
`/save s`<br/>
`/save server backup`<br/>
<br/>

<b>Command: `/stopall {range}`</b><br/>
Stops all motion of everything in the specified {range}.<br/>
A default range of 100m will be used if a value is not specified.<br/>
<br/>

<b>Command: `/suntrack`</b><br/>
Displays the track of a moving sun by creating 20 GPS coordinates. Each coordinate is placed at 1/20 of the time it takes for the sun to orbit, and includes the time information.<br/>
Additional GPS coordinates are placed from the observation point, and along the axis of rotation to indicate exactly along where a sun rotates.<br/>
Note, that the calculation that Keen uses for the sun creates an elliptical orbit, not a circular orbit. As a result you will see the GPS coordinates bunch up on two sides, and space out on adjacent sides. The sun's movement will slow and speed up during these parts of its orbital movement.<br/>
Examples:<br/>
`/suntrack` - will create the default 20 points.<br/>
`/suntrack 4` - will create with 4 points at the cardinal directions.<br/>
`/suntrack clear` - will clear the points that have been created.<br/>