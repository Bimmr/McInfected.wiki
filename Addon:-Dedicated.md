**The Dedicated Addon is only for the PREMIUM version of McInfected**

The Dedicated Addon, makes the server a Dedicated McInfected server. It does this by, adding an Aliases.yml which allows you to make McInfected commands not require the /McInfected part of the command; for example: /Join would make the player join the game.

***

# ░ Table of Contents
###  [Features](#-features)
* [Joining](#joining)
* [Leaving](#leaving)

###  [Files](#-files)
* [Aliases.yml](#aliasesyml)
* [Messages.yml](#messagesyml)
* [config.yml](#configyml)

###  [Chat](#-chat)
* [Variables](#variables)

###  [ServerPing](#-ServerPing)
* [Variables](#variables)

***

## ░ Features
### Joining
The nice thing about this addon, is when a player joins the server, it will find a lobby that hasn't reached the max player limit, and then it will make the player join that lobby.

If the addon is unable to find a suitable lobby, the player will just kicked from the server and be told that there are no available lobbies.

### Leaving
The addon can prevent players from leaving McInfected, if that is what you want, or if you perfer you can setup a command that will be performed by the player the moment they leave McInfected. This command can be used to make a player go back to the hub, or the server lobby. To modify these settings look at the [config.yml](#configyml).


***

## ░ Files
### Aliases.yml
![Aliases.yml](http://i.imgur.com/yWnFash.png)

This config file will appear in McInfected's folder, and it can be fully edited. If you want you can even add more commands into this file, or remove the ones already in there.

***
### Messages.yml

![Messages.yml](http://i.imgur.com/GWDcHH4.png)

The addon will also add this area to the Messages.yml


***
### config.yml

![config.yml](http://i.imgur.com/mgfQyeD.png)

A few commands will be added to the Allowed Commands part of McInfected's config, this is because with the aliases, the player will need to use different commands that aren't normally accounted for by McInfected.

![config.yml](http://i.imgur.com/3UFwMle.png)

Another little section will be added to allow you to change exactly what the player can and can not do.
One of the main things to note here is the `After Leave Command` this is the command the player will use after they leave McInfected (If you have `Block Leave Command` set to false)

***

## ░ Chat
### Variables

This addon adds a few chat formatting variables. Unfortunately, I only know how to set them up with Essentials; Although I assume all other chat formatting plugins will allow for custom variables in their configs.

|Variable |Description|
|--------|-------------|
| {SCORE} | The players score |
| {WINS} | The players wins |
| {KILLS} | The players kills |


## ░ Server Ping
### Variables

This addon adds a few server ping formatting variables. Just throw these into your MOTD(Server ping message) and let the plugin perform its magic.

|Variable |Description|
|--------|-------------|
| < state > | The state of the 1st lobby |
| < arena > | The arena currently being played |
| < lobby > | The 1st lobby's name |
| < maxplayers > | The max allowed player |
| < players > | The current amount of player |
| < timeleft > | The time left for the current gamestate |

* Remove the spaces between  < and >. 
_They are in the table to allow formatting to not break_