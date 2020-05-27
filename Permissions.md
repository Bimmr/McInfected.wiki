## All Permissions
* [Basic Permissions](#basic-permissions)
* [Votes](#votes)
* [Lives](#lives)
* [Score](#score)
* [Extras](#extras)
* [Lobbies](#lobbies)
* [Kits](#kits)


# Basic Permissions
| Permission Nodes|Children Nodes |Description |
| ------------- | ------------- |-------------|
| McInfected.*|McInfected.Default|Provides all basic player permissions|
||McInfected.Admin||
||||
| McInfected.Default|McInfected.Help|Provides **ALL** basic player permissions|
||McInfected.Leave||
||McInfected.Vote||
||McInfected.Join|This is needed to use the command|
||McInfected.Kit|This is needed to use the command |
||McInfected.Arenas||
||McInfected.Lobbys||
||McInfected.Stats||
||||
| McInfected.Leave||Allows players to leave the arena|
| McInfected.Vote||Allows players to vote for their arena|
| McInfected.Arenas||Allows players to list arenas|
| McInfected.Lobbys||Allows players to list lobbys|
| McInfected.Stats ||Allows players to view everyones stats|
| McInfected.Help || Allows players to view the help info


# Votes
|Votes | Decription|
| ------------- | ------------- |
| McInfected.Vote.x5 | Provides the player with a vote that counts 5 times|
| McInfected.Vote.x4 | Provides the player with a vote that counts 4 times|
| McInfected.Vote.x3 | Provides the player with a vote that counts 3 times|
| McInfected.Vote.x2 | Provides the player with a vote that counts 2 times|


# Lives
|Lives | Decription|
| ------------- | ------------- |
| McInfected.Lives.x5 | Provides the player 5 human lives|
| McInfected.Lives.x4 | Provides the player 4 human lives|
| McInfected.Lives.x3 | Provides the player 3 human lives|
| McInfected.Lives.x2 | Provides the player 2 human lives|


# Scores
|Scores | Decription|
| ------------- | ------------- |
| McInfected.Score.x125 | Provides the player with a score multiplier of 1.25|
| McInfected.Score.x150 | Provides the player with a score multiplier of 1.5|
| McInfected.Score.x175 | Provides the player with a score multiplier of 1.75|
| McInfected.Score.x200 | Provides the player with a score multiplier of 2|

# Extras
|Extra| Description|
| ------------- | ------------- |
| McInfected.Extra.ChangeKit | Change a kit no matter how far into a game |
| McInfected.Extra.AnyVote | Vote for any arena no matter the restrictions |
| McInfected.Extra.JoinFull| Allow the user to join a full lobby |
| McInfected.Extra.NotAlpha| Prevent this user from being an alpha infected |

# Lobbies
By default everyone has permissions to join all lobbies, but if you want a player to not have permissions to join a lobby, you just have the add the negative. Remember that the player will still need McInfected.Join to use the join command.
For example you need to give the player `-McInfected.Join.<lobbyName>`


# Kits
By default everyone has permissions to use all kits, but if you want a player to not have permissions to use a kit, you just have the add the negative. Rememeber that the player will still need McInfected.Kit to use the kit command.
For example you need to give the player `-McInfected.Kits.<KitName>`

You can also disable them from getting all the permissions by default in the config.