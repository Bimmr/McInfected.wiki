This wiki is still a major work in progress, but I should finish it some time...
# ░ Table of Contents
###  Basics
*  [Color Codes](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#color-codes)

###  Setup
* [Lobbys](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#lobbys)
* [Arenas](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#arenas)
* [Kits](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#kits)
* [Settings](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#settings)

### Misc
* [Items](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#items)
* [Potions](https://github.com/Bimmr/McInfected/wiki/McInfected---Wiki-Home#potions)

***
## ░ Basics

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
***

## ░ Setup

### Lobbys
Note: _I know the plural of Lobby is Lobbies, but I started coding them as "Lobbys" instead of "Lobbies" and it's to late to go back now!_

When creating a lobby, you can either create one with the command **/McInfected Setup Lobby CreateLobby** or you can navigate through the setup command menu and click on "Create Lobby"

After that, it'll prompt you for a Lobby name.

![Prompt](http://i.imgur.com/kOsrqJs.png)

Just enter the name of the wanted lobby.
When the lobby gets created, it will set the lobby's location to where you are currently standing.
To change this either navigate through the setup command menu, and click Locations, or type **/McInfected Setup Lobby <LobbyName> Location Set**

Using **/McInfeted Setup Lobby <LobbyName> will show all the different ways to modify/configure this lobby.

Now you just need to setup some Arenas

### Arenas

To create an arena, you can either use the command **/McInfected Setup Lobby <LobbyName> Arenas CreateArena** or navigate through the command menu and click Create Arena.

After that it'll prompt you to enter the Arena's name
![Prompt](http://i.imgur.com/HoyxcXv.png)

Once this is created, you're going to want to add some spawns, to do that you can either navigate through the setup menu and set the spawn, or type **/McInfected Seup Lobby <LobbyName> Arenas <ArenaName> Global Edit Set**

Then you're ready to start playing!

### Kits

Kits are one of my favourite things in McInfected. Just the thought that everyone can be playing with different equipment keeps the game fresh and exciting.
Kits are almost all the way configurable.
![Zombie Kit](http://i.imgur.com/WvtruMM.png)

When you go to create a kit you can pretty much just copy and paste a pre-existing kit, then just edit the values, just make sure you put the kit in the right group!

### Settings


***
## Misc

### Items
If you don't know the item name/id of the item you want, I would recommend checking out <http://minecraft-ids.grahamedgecombe.com/> as they have an awesome page that shows all of minecraft's items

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
    

**Misc**

    splash:true       <--- Will turn the potion into a splash potion
    glow:true         <--- Will make the item glow without any enchantments


**CrackShot**

    gun:<Gun name>

### Potions
If you don't know the exact potion name, or the exact potion id, make sure to check out <http://minecraft.gamepedia.com/Status_effect#List_of_effects> for all the potion effects in minecraft.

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