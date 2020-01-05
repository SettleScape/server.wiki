# Perks of the Rankup mod
### Below are the perks of different ranks attainable in `SettleScape` as well as the rankup requirements. Ranking up must be done in order (you cannot go from Wanderer to Explorer for example)

# Index
## Ranks
1. [Wanderer](#Wanderer) (starting rank)
2. [Traveler](#Traveler) (2nd rank)
3. [Settler](#Settler) (3rd rank)
4. [Explorer](#Explorer) (4th rank)
5. [Pathfinder](#Pathfinder) (final rank)

## Frequently Asked Questions
* [What is a rank?](#what-is-a-rank)
* [How do I rank up?](#how-do-i-rank-up)

Link to the config file with all of the below permissions: https://github.com/SettleScape/server/blob/master/plugins/GroupManager/worlds/world/groups.yml
***
# Ranks
## Wanderer
This is the rank players have when joining the server.

### Limit increases
* Auction house auctions allowed: 2
* Shopchest limit amount: 10
* Maximum jobs: 1
* Access to `/home bed` which teleports player to their respawn bed. No other homes are available at this rank.

### Restrictions/Permissions
* Allowed to be a resident of a town*
* Allowed to create a town*

*These permissions are possibly unintended as the config isn't working properly.


## Traveller
This is the rank following Wanderer

### Rankup requirements
* Power level of 50 (you can check this value with command `/stats`)
* $10,000 (you can check this value with command `/bal`)
* 5 diamonds
* 5 obsidian blocks

### Limit increases
* Auction house auctions allowed: 4
* Shopchest limit amount: 20
* Maximum jobs: 1 (same as previous rank)
* Access to `/home bed` and 1 additional home in total. 
    * Use the command `/sethome putAnyNameHere` to set your additional home. Use the command `/home putNameOfHomeToTeleportToHere` to teleport to your set home. Use the command `/delhome putNameOfHomeToDeleteHere` to delete a home.

### Basic quality of life improvements
* Access to mobile crafting table with command `/wb` (short for workbench)
* Access to clear inventory command (TODO: get command)
* Able to edit signs (TODO: get command)
* craftbook.mech.ammeter.use (TODO: clarification)
* craftbook.mech.lightstone.use (TODO: clarification)
* craftbook.mech.paintingswitch.use (TODO: clarification)

### Access to advanced chat features (TODO: clarifications?)
* Access to chat color
* Access to chat format
* Access to chat magic
* Access to chat urls
* Access to craftbook pay
* Access to craftbook pay use


## Settler
This is the rank following Traveler

### Rankup requirements
* Power level of 100 (you can check this value with command `/stats`)
* $20,000 (you can check this value with command `/bal`)
* 5 Ghast tears
* 5 Ender eyes

### Limit increases
* Auction house auctions allowed: 6
* Shopchest limit amount: 30
* Maximum jobs: 2
* Access to `/home bed` and 2 additional homes in total. 
    * Use the command `/sethome putAnyNameHere` to set your additional homes. Use the command `/home putNameOfHomeToTeleportToHere` to teleport to your set home. Use the command `/delhome putNameOfHomeToDeleteHere` to delete a home.

### Cosmetics
* Cosmetic hat
* Cosmetic nickname color
* Cosmetic nickname format
* Cosmetic nickname magic

### Misc
* Abilitiy to place lava


## Explorer

### Rankup requirements
* Power level of 200 (you can check this value with command `/stats`)
* $40,000 (you can check this value with command `/bal`)
* 5 Shulker shells
* 1 Dragon head

### Limit increases
* Auction house auctions allowed: 8
* Shopchest limit amount: 40
* Maximum jobs: 2 (same as previous rank)
* Access to `/home bed` and 3 additional homes in total. 
    * Use the command `/sethome putAnyNameHere` to set your additional homes. Use the command `/home putNameOfHomeToTeleportToHere` to teleport to your set home. Use the command `/delhome putNameOfHomeToDeleteHere` to delete a home.

### New abilities
* Ability to use the `/back` command to teleport back to the place the teleported from. (Example: after using `/home yourHome` to return home during an adventure, you can use `/back` to teleport back to your adventure)
* Ability to use the `/ec` command to open your ender chest at any time


## Pathfinder

### Rankup requirements
* Power level of 400 (you can check this value with command `/stats`)
* $80,000 (you can check this value with command `/bal`)
* 1 Nether star
* 1 Conduit

### Limit increases
* Auction house auctions allowed: 10
* Shopchest limit amount: 50
* Maximum jobs: 3
* Access to `/home bed` and 4 additional homes in total. 
    * Use the command `/sethome putAnyNameHere` to set your additional homes. Use the command `/home putNameOfHomeToTeleportToHere` to teleport to your set home. Use the command `/delhome putNameOfHomeToDeleteHere` to delete a home.

### New abilities
* 50% of obtaining a mob spawner when breaking it

### Superpowers
* Ability to extinguise yourself if on fire by using command `/ext` at any time
* Ability to refill your hunger meeter by using command `/feed` once every 3 minutes. Shares a cooldown timer with the heal superpower.
* Ability to refill your healthbar by using command `/heal` once every 3 minutes. Shares a cooldown timer with the feed superpower.


# FAQ
## What is a rank?
Every player begins at Wanderer rank. You are able to rank up through progressing in the server and reaching various goals. Each rank has a power level (All you McMMO levels added together) as well as a monetary and material cost. When you gain the requirements to reach the next rank, you can use the command `/rankup` to rankup and receive the next rank's perks.
## How do I rank up?
After obtaining all the requirements for ranking up, use the command `/rankup`. You can check your current money with the command `/bal` (short for balance). Make sure the item requirements for the rankup are in your inventory. `CAUTION: ranking up will CONSUME the items, so make sure you're okay with losing them before ranking up`