On the first start your server will create two files. One is a config file (it's named like 'Config_{worldId}.cfg') the other contains your message of the day (usually named like 'Motd_{suffix}.txt). Simply type any text in the motd file, save it and it will appear in a mission screen when you join the server.  But keep in mind that you need to restart the server once you edited the file to make the changes appear ingame. We'll add a command for dealing with anything related to the motd later. If the file doesn't contain any text, the motd is disabled thus no mission screen will appear.

<h1>File locations</h1>
Configuration files will be stored in the following locations.

Single player and privately hosted games:
%AppData%\SpaceEngineers\Storage\316190120.sbm_midspace.adminscripts

Dedicated Server:
%AppData%\SpaceEngineersDedicated\Storage\316190120.sbm_midspace.adminscripts

Dedicated Server service are stored under name of the Service instance:
C:\ProgramData\SpaceEngineersDedicated\{ServiceName}\Storage\316190120.sbm_midspace.adminscripts
 
<h1>Configuration:</h1>
The other file contains the server configuration. The file is XML based, for learning how to use XML please visit http://www.w3schools.com/xml/. The server configuration contains several settings and we might add some more later. Currently it contains the following:
- 'WorldLocation'
This is not a setting at all. It just let you know to which world this cfg is connected so that you don't have to search which one has the id the file name contains.
- 'MotdFileSuffix'
This setting refers to the suffix of your motd file. By changing it you can set several worlds to one motd file or each world to another one. If you change it and no file with this suffix can be found, a new empty motd file will be created. By default it is the name of the world.
- 'MotdHeadLine'
With this setting you can set a title to your message of the day. It will appear as the objective of the mission screen the motd is displayed in. Don't use too many characters here otherwise they might appear outside the mission screen. About 30 characters should be fine in most cases. 
- 'MotdShowInChat'
If this is set to true, the motd will appear as a chat message instead of a mission screen. Keep in mind that the head line will not appear in chat.
 
<h1>Motd variables:</h1>
There are some variables you can use in the text of the motd that will be initialized when the server starts. Currently the following are available:<br/>
- %SERVER_NAME% - will be replaced by the server's name<br/>
- %SERVER_PORT% - will be replaced by the server's port<br/>
- %WORLD_NAME% - will be replaced by the loaded world's name<br/>
If you have ideas for further variables please let us know.