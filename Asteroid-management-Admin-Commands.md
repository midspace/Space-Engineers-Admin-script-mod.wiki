The following are Admin only commands for asteroid management:
<table>
<tr><td><b>/listasteroids {filter}</b></td><td>List in-game asteroids. Optional {filter} to refine your search by name.</td></tr>
<tr><td><b>/listplanets {filter}</b></td><td>List in-game planets. Optional {filter} to refine your search by name.</td></tr>
<tr><td><b>/rotateroid {name} {yaw} {pitch} {roll}</b></td><td>Rotates the specified Asteroid {name} about {yaw} {pitch} {roll}.<br/>

Examples:<br/>
/rotateroid baseasteroid1 -90 180 0</td></tr>
<tr><td><b>/createroid {X} {Y} {Z} {Size} {Name}</b></td><td>Creates an empty Asteroid space at location {X,Y,Z} of cubic {Size}. The size must be multiple of 64.</td></tr>
<tr><td><b>/createroidsphere {Name} {X} {Y} {Z} {Parts} {Material} {Diameter}</b></td><td>This command is used to generate a sphere asteroid at the exact center of the specified co-ordinates, with multiple layers.<br/>
This command is limited to offline only, as it is too processor intensive to run in a multiplayer game.<br/>
<br/>
/createroidsphere {Name} {X} {Y} {Z} {Parts} {Material1} {Diameter1} {Material2} {Diameter2} {Material3} {Diameter3} ....<br/>
<br/>
  {Name} ~ the base name of the asteroid file. A number will be added if it already exists.<br/>
  {X} {Y} {Z} ~ the center coordinate of where to place the asteroid.<br/>
  {Parts} ~ specify to break the sphere down into smaller chunks. Either 1-}whole sphere, 2-}hemispheres, 4 or 8 parts.<br/>
  {Material} ~ the material of the layer. An empty layer can be specified with 'none'.<br/>
  {Diameter} ~ the diameter of the layer.<br/>
  ... ~ Additional material and diameters can be specified for additional layers.<br/>
<br/>
Note:<br/>
The larger the asteroid, the longer it will take to generate. More than 2000m can as much as an hour on some computers.<br/>
The flat faces on the inside of the multi part asteroids will seem to become invisible at a distance.<br/>
<br/>
Examples:<br/>
  /createroidsphere sphere_solid_stone 1000 1000 1000 1 Stone_01 100<br/>
<br/>
  /createroidsphere sphere_hollow_stone 2000 2000 2000 8 Stone_01 200 none 180<br/>
<br/>
  /createroidsphere sphere_3_tricky_layers 3000 3000 3000 2 Stone_01 200 none 180 Stone_01 160 none 140 Stone_01 120 none 100<br/>
<br/>
  /createroidsphere sphere_layers 8000 8000 8000 2 Stone_01 200 Iron_01 180 Nickel_01 100 Cobalt_01 90 Magnesium_01 80 Silicon_01 70</td></tr>
<tr><td><b>/roidfill {name} {material}</b></td><td>Fill the specified Asteroid {name} with the {material}, replacing all other materials. ie,
/roidfill baseasteroid1 gold_01</td></tr>
<tr><td><b>/roidreplace {name} {material1} {material2}</b></td><td>In Asteroid {name} will replace {material1} with {material2}. ie, 
/roidreplace baseasteroid1 stone_01 gold_01</td></tr>
<tr><td><b>/listvoxels {filter}</b></td><td>List stock voxels that can be placed. Optional {filter} to refine your search by name.</td></tr>
<tr><td><b>/addvoxel {X} {Y} {Z} {Name}</b></td><td>Add stock voxel asteroid {Name} at location {X,Y,Z}.</td></tr>
<tr><td><b>/scanore ['clear'] {range}</b></td><td>Looks for ore within {range} in all nearby asteroids and tags them with GPS. Optional word 'clear' to remove gps.<br/>
<br/>
Examples:<br/>
/scanore 2000<br/>
/scanore clear 3000</td></tr>
</table>