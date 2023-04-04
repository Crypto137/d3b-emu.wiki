This page lists commands available in d3b-emu.

Use ''!commands'' in your server console to get an up-to-date list with all server-commands.

##  Console Commands
* !help [command] - short description of syntax and result
* !commands - returns a list of all commands
* !lookup [actor|rope|conv|monster|power|world|qr|la|weather|scene|eg|item] [pattern] - Searches in SNO database
* !account [show|add|delete|setpassword] - Provides account managment commands
* !account setuserlevel [owner|admin|gm|user] - Set user-levels for players
* !services [client] - List emunet services provided by the server
* !rpcobject - Lists rpc-objects
* !stats [system] - Renders statistics
* !uptime - Renders uptime statistics
* !version - Renders server version
* !motd - Renders message of the day
* !server - Allows you to control server and start/stop them
* !debug - Ingame debug commands
* !draw [worldId] - Draws current world's visualization

## In-game commands
These commands can not be invoked from the console. You have to log in with a character and send a whisper to the server account to invoke these commands.

* !spawn [amount] [actorSNO] - Spawns a mob
* !tp - Transfers your character to another world
* !town - Transfers your character back to town
* !whoami - Returns information about current logged in account
* !levelup [number_of_levels] - Levels your character, optionally specifiy the number of levels
* !item [item_name] [quantity] - Spawns an item (see the item list [[here|Item Strings]], use Non-NLS Key item column for "item_name")
* !gold [amount] - Adds gold to your character
* !allskills - Unlocks Stone of Recall, Cauldron of Jordan, and Nephalem Cube for your character
* !conversation [conversationSNO] - Starts a conversation
* !quest [triggers | trigger eventType | eventValue | advance snoQuest] - Retrieves information about quest states and manipulates quest progress