# Managing mods

## 1.4 or newer

It is possible for the tModLoader server to install mods for you on linux hosts, instructions for that can be found Under `File manager -> DedicatedServerUtils`, however, this is not required.

Since client and server need an exact mod match including version, the easiest way to get the mod files to put into the server is to download the mods on your client, and then make a modpack out of it in the in-game menus. 

#### The install options are not mutually exclusive, you can do a combination of the two, assuming you are on 1.4+

### Option 1 (recommended for easy setup)
In the **Modpacks** menu in-game, there is a button on a modpack called **Export Pack Instance**. This will Create a folder for your pack in the install directory containing your mods and mod configs, and also an install.txt if you wish to use the utility tool(`File manager -> DedicatedServerUtils`) to install mods for you (or use AMP's tool under **SteamCMD and Updates** in the settings). The entire contents of the `SaveData` subdirectory can be uploaded via file browser or FTP (_as amp user, not root/admin_) into the `ModLoader` folder of your instance. This is easier with FTP due to the folder structure.

### Option 2 (allows easier changing of modpacks on a single server without deleting files)
Using either the web interface or an SFTP connection to your instance (_as amp user, not root/admin_), transfer the mod files into your configured mod folder. (Default `ModLoader/Mods`) (for the client these are stored by default in `Documents/My games/Terraria/ModLoader/Mods` on windows)
If you want to use a modpack to set which mods to enable, create a folder name `ModPacks` (Case-sensitive!) in your configured mods folder, and enter your modpack file there (should be a `.json` in `Documents/My games/Terraria/ModLoader/Mods/ModPacks`). Then in the configuration set the modpack name to the name of that file without the `.json` extension. 

This modpack file can be made manually, as it is an array of the mod names (which is the file name minus the extension) as strings.

Mods that are 'client-side only' still need to be present on the server, because joining players will have the active mods synced to the server, including visual or music only mods

Keep in mind that mods can impact your servers load time, world generation, performance and stability. Please use mods with care. In some cases generating the world on client and transferring it over can be more reliable. tModLoader server does not support the 'xl' world size some mods add.

## 1.3 or older

Setup is mostly the same with a few exceptions:

The tModLoader server will not automatically install mods for you, and while it is possible to browse and install mods using the command line, it is not recommended, and this menu is not visible in the default configuration.

For installing modpacks manually, only option 2 is available for 1.3 or older

# Mod configurations

Mod configuration files are stored in a user directory, and sadly cannot be configured otherwise. This root user directory is
* `<document directory>\My Games\Terraria\tModLoader` on Windows (along the lines of `C:\Windows\ServiceProfiles\NetworkService\documents\my games\terraria` on windows server)
*  `~/.local/share/Terraria/tModLoader` For Linux