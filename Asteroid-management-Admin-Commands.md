The following are Admin only commands for asteroid management:<br/>
<br/>

<b>Command: `/listasteroids {filter}`</b><br/>
List in-game asteroids. Optional {filter} to refine your search by name.<br/>
<br/>

<b>Command: `/listplanets {filter}`</b><br/>
List in-game planets. Optional {filter} to refine your search by name.<br/>
<br/>

<b>Command: `/deleteplanet {filter}` or `/delplanet {filter}`</b><br/>
Deletes the targeted planet.<br/>
Optional filter to delete the specified planet by hotlist <#> or name.<br/>
<br/>

<b>Command: `/rotateroid {name} {yaw} {pitch} {roll}`</b><br/>
Rotates the specified Asteroid {name} about {yaw} {pitch} {roll}.<br/>
Examples:<br/>
`/rotateroid baseasteroid1 -90 180 0`<br/>
<br/>

<b>Command: `/createroid {X} {Y} {Z} {Size} {Name}`</b><br/>
Creates an empty Asteroid space at location {X,Y,Z} of cubic {Size}. The size must be multiple of 64.<br/>
This empty Voxel space is so that you may fill it using the Voxel Hands.<br/>
<b>NOTE: This can now be done with game's Spawn menu. Press `SHIFT F10` and select `Empty Voxel Map`, then spawn at your preferred location.</b><br/>
<br/>

<b>Command: `/createroidsphere {Name} {X} {Y} {Z} {Parts} {Material} {Diameter}`</b><br/>
This command is used to generate a sphere asteroid at the exact center of the specified co-ordinates, with multiple layers.<br/>
This command is limited to offline only, as it is too processor intensive to run in a multiplayer game.<br/>
Multiple layers are achieved with additional {Material} and {Diameter} parameters.<br/>
`/createroidsphere {Name} {X} {Y} {Z} {Parts} {Material1} {Diameter1} {Material2} {Diameter2} {Material3} {Diameter3} ....`<br/>
  {Name} ~ the base name of the asteroid file. A number will be added if it already exists.<br/>
  {X} {Y} {Z} ~ the center coordinate of where to place the asteroid.<br/>
  {Parts} ~ specify to break the sphere down into smaller chunks. Either 1-}whole sphere, 2-}hemispheres, 4 or 8 parts.<br/>
  {Material} ~ the material of the layer. An empty layer can be specified with the word 'none'.<br/>
  {Diameter} ~ the diameter of the layer.<br/>
  ... ~ Additional material and diameters can be specified for additional layers.<br/>
Examples:<br/>
  `/createroidsphere sphere_solid_stone 1000 1000 1000 1 Stone_01 100`<br/>
  `/createroidsphere sphere_hollow_stone 2000 2000 2000 8 Stone_01 200 none 180`<br/>
  `/createroidsphere sphere_3_tricky_layers 3000 3000 3000 2 Stone_01 200 none 180 Stone_01 160 none 140 Stone_01 120 none 100`<br/>
  `/createroidsphere sphere_layers 8000 8000 8000 2 Stone_01 200 Iron_01 180 Nickel_01 100 Cobalt_01 90 Magnesium_01 80 Silicon_01 70`<br/>
<b>Note:</b> The larger and more complex the asteroid, the longer it will take to generate. More than 2000m can as much as an hour on some computers.<br/>
The flat faces on the inside of the multi part asteroids will seem to become invisible at a distance.<br/>
If you need Sphere asteroids on a dedicated server, then a tool like SEToolbox is required to copy them across from your single player world.<br/>
<br/>

<b>Command: `/roidfill {name} {material}`</b><br/>
Fill the specified Asteroid {name} with the {material}, replacing all other materials. ie,
/roidfill baseasteroid1 gold_01<br/>
<br/>

<b>Command: `/roidreplace {name} {material1} {material2}`</b><br/>
In Asteroid {name} will replace {material1} with {material2}. ie, 
/roidreplace baseasteroid1 stone_01 gold_01<br/>
<br/>

<b>Command: `/listvoxels {filter}`</b><br/>
List stock voxels that can be placed. Optional {filter} to refine your search by name.<br/>
<br/>

<b>Command: `/addvoxel {X} {Y} {Z} {Name}`</b><br/>
Add stock voxel asteroid {Name} at location {X,Y,Z}.<br/>
<br/>

<b>Command: `/scanore ['clear'] {range}`</b><br/>
Looks for ore within {range} in all nearby asteroids and tags them with GPS. Optional word 'clear' to remove gps.<br/>
Examples:<br/>
`/scanore 2000`<br/>
`/scanore clear 3000`<br/>