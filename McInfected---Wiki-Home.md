# ░ Table of Contents
###  [Basics](#-basics)
* [What is McInfected](#what-is-mcinfected)
* [Color Codes](#color-codes)
* [Plugin Stopped Working](#plugin-stopped-working)

###  [Setup](#-setup)
* [Tutorial](#tutorial)
* [Lobbys](#lobbys)
* [Arenas](#arenas)
* [Kits](#kits)
* [Settings](#settings)

### [Misc](#-misc)
* [Items](#items)
* [Potions](#potions)

### Other Pages
* [Signs](https://github.com/Bimmr/McInfected/wiki/Signs)
* [Commands](https://github.com/Bimmr/McInfected/wiki/Commands)
* [Permissions](https://github.com/Bimmr/McInfected/wiki/Permissions)
* [Developer API](https://github.com/Bimmr/McInfected/wiki/Developer-API)

### Addons
* [Ranks](https://github.com/Bimmr/McInfected-Ranks/wiki)
* [Shops](https://github.com/Bimmr/McInfected-Shops/wiki)
* [Dedicated](https://github.com/Bimmr/McInfected-Dedicated/wiki)
* [CustomSigns](https://github.com/Bimmr/McInfected-CustomSigns/wiki)
* [KitNPC](https://github.com/Bimmr/McInfected-KitNPC/wiki)
* [LobbyItems](https://github.com/Bimmr/McInfected-LobbyItems/wiki)
* [LeaderBoards](https://github.com/Bimmr/McInfected-Leaderboard/wiki)

***
## ░ Basics

### What Is McInfected
McInfected is a popular game mode from Call of Duty's Modern Warfare 3. This plugin tries its' best to replicate that gamemode and turn it into a Minecraft minigame. The objective of this game for humans is to simply outlast and fight the zombies. But you only have one life. Once you get bitten, then you turn into a zombie and are forced to infect the ones who were once your allies and friends. Humans. If you happen to get caught by the horde, your objective as a zombie is to infect all the humans before the timer is up. 

### Color Codes
All messages in Infected support color codes. The way you use these color codes are by typing &<?> and then you replace the <?> with the color code you want.

Note: If a color code is used in the same message as a format code, make sure the color code goes first to get the wanted effect.

	Code    Result
	
	&0      Black
	&1      Dark Blue
	&2      Dark Green
	&3      Dark Aqua
	&4      Dark Red
	&5      Purple
	&6      Gold
	&7      Gray
	&8      Dark Gray
	&9      Blue
	&a      Green
	&b      Aqua
	&c      Red
	&d      Light Purple
	&e      Yellow
	&f      White
	
	&k      Obfuscated
	&l      Bold
	&m      Strikethrough
	&n      Underline
	&o      Italic
	&r      Reset

	&x      Random Color
	&y      Random Format

### Plugin Stopped Working
If this ever happens, make sure to check your servers console for the big nasty error it spat out. Once you find it, just upload it to a website like <www.pastebin.com> and create a ticket, and i'll look into it!
***

## ░ Setup

**Somethings to note when setting McInfected up are:**
- _McInfected does not protect the arena/lobby, it just prevents the users in it from breaking anything they're not supposed to._
- _You can have the lobbys in a different world from other lobbies or the regular world, but try and keep the lobby and its arenas in the same world._

### Tutorial
<a href="http://www.youtube.com/watch?feature=player_embedded&v=F5xgDjVM7jo
" target="_blank"><img src="http://img.youtube.com/vi/F5xgDjVM7jo/0.jpg" 
alt="Tutorial" width="340" height="280" border="10" /></a>

### Lobbys
Note: _I know the plural of Lobby is Lobbies, but I started coding them as "Lobbys" instead of "Lobbies" and it's to late to go back now!_

When creating a lobby, you can either create one by opening the setup menu (**/McInfected Setup**) or with the command **/McInfected Setup Lobby CreateLobby** or you can navigate through the setup command menu and click on "Create Lobby"

After that, it'll prompt you for a Lobby name.

![Prompt](http://i.imgur.com/kOsrqJs.png)

Just enter the name of the wanted lobby.
When the lobby gets created, it will set the lobby's location to where you are currently standing.
To change this either open the setup menu (**/McInfected Setup**) or navigate through chat menu, and click Locations, or type **/McInfected Setup Lobby <LobbyName> Location Set**

Using **/McInfeted Setup Lobby <LobbyName> will show all the different ways to modify/configure this lobby.

Now you just need to setup some Arenas

### Arenas

To create an arena, you can either use the command **/McInfected Setup Lobby <LobbyName> Arenas CreateArena** or by opening the setup menu (**/McInfected Setup**) and navigating through it.

After that it'll prompt you to enter the Arena's name
![Prompt](http://i.imgur.com/HoyxcXv.png)

Once this is created, you're going to want to add some spawns, to do that you can either navigate through the setup menu and set the spawn, or type **/McInfected Seup Lobby <LobbyName> Arenas <ArenaName> Global Edit Set**

Then you're ready to start playing!

### Kits

Kits are one of my favourite things in McInfected. Just the thought that everyone can be playing with different equipment keeps the game fresh and exciting.
Kits are almost all the way configurable.
![Zombie Kit](https://i.imgur.com/Afoahdu.png)

When you go to create a kit, you can either create one by opening the setup menu (**/McInfected Setup**) and choosing kits, or you can pretty much just copy and paste a pre-existing kit from the _Kits.yml_, then just edit the values, **just make sure you put the kit in the right group**!

### Settings
Settings by default are global, but with a little copy and paste, then can be set per lobby.

![Like this](http://i.imgur.com/4F9dZRT.png)


The default config is as follows

```YAML
# default Config.yml - Last Edited in v0.1.7
# +-------------------------------------------------------------------------------------------+
# | For help with the file, visit here: https://github.com/Bimmr/McInfected/wiki/             |
# +-------------------------------------------------------------------------------------------+
# MySQL support
MySQL:
  Enable: false
  Host: 127.0.0.1
  Port: 3306
  Database: minecraft
  Username: user
  Password: pass
# What should we do when we check for an update?
Updates:
  Check: true
  Download: false
# What style of GUI did you want(glass/piston)
GUI Style: piston
# What commands are allowed in the lobby besides infected commands?
Allowed Commands:
- /tell
- /helpop
# How much score gets added/removed when certain events happen
Score System:
  Kill: 10
  Death: -1
  Surviving: 5
  Infecting: 5
  Win: 15
  Loose: -1
  GameEnd: 5
Settings:
# Useful for the developer to see whats going on
  Debug Mode: false
# Using the death event will remove some of the combat lag
  Use Death Event: true
# Require players to have an empty inventory before joining
  Require Empty Inventory: false
Global:
  Time:
# How long is each game state? (Seconds)
    Voting: 20
    Infecting: 20
    Game: 300
  Game:
# What percent of the in game players will become alpha zombies?
    Alpha Percent: 0.25
# How many players are needed in the lobby before it auto starts?
    Auto Start: 2
# How many players are allowed to be in a single lobby?
    Max Players: 20
  Players:
# Once a game has started, are players still allowed to join?
    Allowed To Join Started Games: true
# Should the players be able to loose hunger in game?
    Allowed To Loose Hunger: false
# Should the humans be able to regenerate health in game?
    Allowed To Regenerate Health: false
  Misc:
# Are mobs allowed to target players in game?
    Mobs Can Target Players: false
# After winning a game (Human Survivors or Alpha Zombies) What rewards do they get
  Rewards:
  - $10
  - id:260 name:&2&lApple_Of_The_Zombies
# Is the user allowed to break blocks? And if so what type?
  Blocks:
    Can Break: false
    Allowed Blocks:
    - id:wool data:15
# What kits are allowed to be used in this lobby
  Allowed Kits:
  - all
# What kits are not allowed to be used in this lobby(Follows same format as Allowed Kits
  Blocked Kits: []
    
    
```
***

## ░ Misc

### Items
If you don't know the item name/id of the item you want, I would recommend checking out <http://minecraft-ids.grahamedgecombe.com/> as they have an awesome page that shows all of Minecraft's items

For the people who already have items on their server they want to use, they can always use McInfected's Item code command and see the item. **/McInfected Admin ItemCode**

I think that the way McInfected handles items is a cool approach because it allows full customization to each and every item. Below is how McInfected creates the Items.

**Item Type**

    id:<Item Id or Name>
    item:<Item Id or Name>


**Item Durability/Data**

    data:<Item Durability>
    

**Amount**

    amount:<Amount>
    quantity:<Amount>
    

**Enchantments**

I recommend using the Enchantment ID, which can be found on <http://minecraft.gamepedia.com/Enchanting#Enchantments>, as Spigot/Bukkit names the enchantments a little differently than what you would expect.

    enchant:<Enchantment Id or Name> <--- Not putting an enchant levels means level 1
    enchantment:<Enchantment Id or Name>-<Enchantment Level>
    

**Item Name**

    name:<Item Name>
    title:<Item Name>
    

**Lore**

    lore:<Line_1|Line_2>


**Skull Heads**

    owner:<Player Name> <--- Used on Skulls
    player:<Player Name>
    

**Leather Colors**

    color:<red>,<green>,<blue> - Used on Leather Armor(http://www.colorschemer.com/online.html)
    colour:<red>,<green>,<blue> - Used on Leather Armor(http://www.colorschemer.com/online.html)
    

**Custom Potions**

    potion:<potion type>,<duration>,<amplifier>
    

**Attributes**

Attributes are something that was added in Minecraft 1.10. It allows you to add/replace/multiply-percent different modifiers to different items based on where the item is.
* [Attribute Types](http://bimmr.github.io/BimmCore/me/bimmr/bimmcore/items/attributes/AttributeType.html)
* [Slots](http://bimmr.github.io/BimmCore/me/bimmr/bimmcore/items/attributes/Slot.html)
* Value <- Number value
* [Operations](http://bimmr.github.io/BimmCore/me/bimmr/bimmcore/items/attributes/Operation.html)

`attribute:<Attribute Type>,<Slot>,<Value>,<Operation>`
    

**Misc**

    splash:true       <--- (No Longer Supported since McInfected 1.3.2)
    glow:true         <--- Will make the item glow without any enchantments


**CrackShot**

You would probably want to check out CrackShot's wiki on how to make its items work for other plugins: https://github.com/Shampaggon/CrackShot/wiki/Frequently-Asked-Questions#flexibility

    gun:<Gun name>

### Potions
If you don't know the exact potion name or the exact potion id, make sure to check out <http://minecraft.gamepedia.com/Status_effect#List_of_effects> for all the potion effects in Minecraft.

**Potion**

    type:<Potion Name or ID>
    id:<Potion Name or ID>
    potion:<Potion Name or ID>

    
**Duration**   
   
    duration:<duration>
    time:<duration>
    length:<duration>


**Power**

    amplifier:<power>
    strength:<power>
    power:<power>