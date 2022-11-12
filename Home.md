# A brief overview of the features of this project.

This projects goal is to implement the game Heroes of Might and Magic 3 into the terminal, with as many features from the original game as possible.

The game is written in Python.
The program consists of 3 .py files; main, entities and renderer.
* Main shows startup info, collects number of players, player names, chosen kingdoms, calls methods to create objects for the setup and keeps track of current players turn. 
* Renderer runs rendering of the town view. There is also a map and battlefield renderer - these are not in renderer.py but in the third file 'entities.py'.
* Entities contains everything else that is necessary for the game to run, including following objects:

### * Player
The player object houses attributes for player name, kingdom, in-game resources such as gold and stone, daily resource increase from mines.
It houses a list of heroes and towns belonging to this player as well as current day and week.

### * Town
Every player starts with a town matching the players' chosen kingdom. At the time of this writing the towns are rendered to look the same, since coding different renderings is quite time-consuming.
However, there are several differences between towns depending on kingdom, such as highlight color, dwelling names, dwelling cost and maximum Mage Guild level.
Naturally, the units for purchase in each town are unique to that kingdom, as are the spells in the mage guild.
Some attributes for the town object include currently operating player, available units for recruitment, built dwellings/structures, defending army, if such exists.
Currently available spells, future available spells. Kingdom color. Prices of buildings.

If a player conquers a town, they can enter it and recruit units from that kingdom, build structures and do everything the former owner of the town could.

### * Hero
Each hero has a name, an operating player and attributes for the different skills; Attack, defense, knowledge and spell power.
The hero also keeps their spellbook, if they have one (buy one in a mage guild if not) and a list of artefacts. The hero object also keeps track of movement points and the hero's army, and if they currently have a boat and are able to cross water.

### * Unit
The unit is a troop in a town or hero army, and is operated by such entity. They have names and attributes directly copied from the original game, such as Gremlin, Angel, Behemoth, Mage, Naga, etc. 
The unit also keeps track of any spells currently affecting them and their location on the battlefield.

### * Gameboard and Landscape
These two objects works in tandem to display either the map or the battlefield, or even the town.
In short, a gameboard is a 2D-array of landscapes.
For the map the landscapes are hills, plains, water, with resources and mines or rogue enemies and heroes etc.
For a battlefield the landscapes are void of such objects, instead they are used to house and display troops and corresponding info.
For the town, the landscapes are filled with symbols to, when fully printed, display the entire current state of the town.

## Methods
The game has 40 unique methods for the different needs of the users. Entities.py contains over 2200 lines of code.