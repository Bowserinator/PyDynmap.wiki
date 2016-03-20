Using PyDynmap should be simple.
#####Starting out
To create a class for you to use:
```
import pyDynmap
dynmap = pyDynmap.Dynmap("dynmap.server.com") #Your server dynmap ip here, same as the one for viewing online
```
#####Now you can use any of these example functions
```
dynmap.getServerTick() #[String] Returns server time in ticks, from 0-24000, see http://minecraft.gamepedia.com/Tick
dynmap.getServerTime() #[String] Returns server time, from 00:00 to 23:59. 

dynmap.getPlayers() #[Dictionary] Returns dictionary of all players, ie { "name": {"account":"AccountName"... }, "name2": { ... }}
dynmap.getPlayerData(name) #[Dictionary] Returns a dictionary: {"name":"accountName", "x":x,"y":y,"z":z, "health": health, "armor":armor, "world":"world"}, errors if player is hidden/not online

dynmap.isThundering() #[Boolean] Returns if it is thundering
dynmap.hasStorm() #[Boolean] Returns if there is a storm

dynmap.getFace(player, res="32x32") #[String] Returns image link for user's face tile, resolutions available are 32x32, 16x16 and 8x8. If player doesn't exist throws error.




```
