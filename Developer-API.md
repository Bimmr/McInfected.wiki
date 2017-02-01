This page does get forgotten about, if something doesn't work as it should please let me know so I can update this page.
***


## Using McInfected
* To start off you would probably want to add McInfected to either your plugin's depends or softdepends.  
  `depend: [McInfected]` or `softdepend: [McInfected]`

* `McInfected mcInfected = (McInfected)(Bukkit.getPluginManager().getPlugin("McInfected")`

# Table Of Contents
* [Lobbies](#Lobbies)
* [Arenas](#Arenas)
* [Players](#Players)
* [Stats](#Stats)
* [Events](#Events)

### Lobbies
 Lobbies are probably going to be the main thing that you need to get/use.  
  `McInfected#getLobbyManager().getLobby("LobbyName")` will return the LobbyManager instance. From here you can get the lobby.

### Arenas
  In order to get an arena you'll need to get the ArenaManager from the Lobby.  
  `McInfected#getLobbyManager().getLobby("LobbyName").getArenaManager()` From there you can get the arena's info.

### Players
  In McInfected players get saved as an `IPlayer`. You can get the player's IPlayer by getting the LobbyManager and then getting the IPlayer.  
  `McInfected#getLobbyManager().getIPlayer(player)`

### Stats
  To get a player's stats you'll need to get their IStats, there are two ways to do this.  
  1. Use `IPlayer#getIStats()`
  2. Create a new IStats. `IStats stats = new IStats("playername")` This will check if the player is in the lobby and if the answer is yes it will grab their IStats instead of making a brand new one.

## Event
 McInfected has a few events that you can listen for:
 * **McInfectedDeathEvent**--Called before a player dies
 * **McInfectedEquipEvent**--Called before a player gets equipped
 * **McInfectedInfectEvent**--Called before a player gets Infected
 * **McInfectedJoinEvent**--Called before a player joins the game
 * **McInfectedLeaveEvent**--Called before a player leaves the game
 * **McInfectedReloadEvent**--Called before McInfected reloads
 * **McInfectedResetEvent**--Called when a player gets their info reset (Normally used when a game ends and the player goes back to the lobbby)
 * **McInfectedRespawnEvent**--Called before a player respawns
 * **McInfectedRestoreEvent**--Called before a player gets restored to before they joined
 * **McInfectedTimerEvent**--Called when the timer switches the gamestate 