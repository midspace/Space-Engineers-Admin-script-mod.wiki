NOTE: This feature is considered as work in progress. We won't be responsible for any damage that might occur even if a ship is inside a protection area.

This command is used to administrate protection areas. They can be added, removed and listed. Inside of protection areas grids cannot be damaged and only be modified by players who own one or more blocks on the ship.

`/protectionarea add <name> <x> <y> <z> <size> <shape>`

Creates a protection area at the given coordinates with the given size and shape. The name is a unique identifier, so choose it wisely!<br/>
Example: `/pa add Safezone 0 0 0 5000 sphere`<br/>
-> Creates a sphere with the radius 5000 at the position X: 0, Y: 0, Z: 0. Inside the sphere nothing can be destroyed.<br/>

Shapes:<br/>
- `cube`, `cubic`<br/>
- `sphere`, `spherical`<br/>

`/protectionarea remove <name>`<br/>
Removes the protection area with the given name.<br/>
Example: `/pa remove Safezone`<br/>
-> Removes the protection area named Safezone if it exists.<br/>

`/protectionarea list`<br/>
Lists all protection areas.<br/>

Alias: `/pa`<br/>
We know that '/protectionarea' is a bit long. Just use '/pa' instead and be happy!