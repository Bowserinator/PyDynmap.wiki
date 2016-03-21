Using PyDynmap should be simple.
#####Starting out
To create a class for you to use:
```
import pyDynmap
dynmap = pyDynmap.Dynmap("dynmap.server.com") #Your server dynmap ip here, same as the one for viewing online
```
#####Now you can use any of these example functions
```
dynmap.getServerTick() #[Int] Returns server time in ticks, from 0-24000, see http://minecraft.gamepedia.com/Tick
dynmap.getServerTime() #[String] Returns server time, from 00:00 to 23:59. 

dynmap.getPlayers() #[Dictionary] Returns dictionary of all players, ie { "name": {"account":"AccountName"... }, "name2": { ... }}
dynmap.getPlayerData(name) #[Dictionary] Returns a dictionary: {"name":"accountName", "x":x,"y":y,"z":z, "health": health, "armor":armor, "world":"world"}, errors if player is hidden/not online

dynmap.isThundering() #[Boolean] Returns if it is thundering
dynmap.hasStorm() #[Boolean] Returns if there is a storm

dynmap.getFace(player, res="32x32") #[String] Returns image link for user's face tile, resolutions available are 32x32, 16x16 and 8x8. If player doesn't exist throws error.
dynmap.getChunkImage(x,z,zoom=0,world="overworld",render="flat") #[String] Returns image link for given chunk
#Zoom is anywhere from 0-5, world is overworld, nether or end, and render is flat or 3d

dynmap.getClaims() #[Dictionary] Returns claims dictionary
Returns in this format:
{ [claimOwner + "_" + claimID + "_" + world]: 
  {
    "trust": [] #players trusted to the claim
    "accessTrust":[] #players with access trust to claim
    "containerTrust":[], #players with container trust to claim
    "type":claimType,  #Type of claim, ie user claim, admin claim
    "ID":claimID,  #Id of the claim. Just a number, not very important
    "claimTeleport":claimTeleport, #String for command to teleport
    "permTrust": [] , #Users with permission trust
    "world":world, #World of claim ,ie overworld, nether or end
    "corners":[ x1, z1, x2, z2 ], #Coordinates of claim corners
    "ybottom": ybottom,  #Bottom y value of claim
    "ytop": ytop,  #Top y value of claim
     "data": {
          "fillColor": fillColor,  #Fill color of claim in web browser
          "fillOpacity": fill,  #Opacity of claim in web browser
          "label": label  #Label of claim when viewed in web browser
    },
     "xwidth": x,    #X width of claim
     "zwidth": z,    #Z width of claim
     "area": area   #Int of claim area in blocks
  }
}

dynmap.getClaimPlayer(player,world="all") [Array] #Returns claims in above format for player. World defaults to all, otherwise you can only specify 1 world to get claims for. 
```
#####IMPORTANT
To avoid unnecessary CPU usage you don't want to update all the time. So before running said commands do this:
```
dynmap.update() #Updates data so everything is up to date.
```
