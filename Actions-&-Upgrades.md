Actions are how the player influences the game. At the start of each turn, the player will be given two actions to choose one from. After the player has performed the action to its end, their turn ends and the advancement phases begin.

If any crystals are fully grown at the start of the players turn, these crystals are converted into upgrades that improve an action or creature for the rest of the run. For each fully grown crystal, the player will be given two upgrades to choose one from. The code for all the upgrades can be found [here](https://github.com/TriffnixXIV/ForstForward/blob/main/Source/Code/UpgradeFactory.gd).

# Action Generation
The actions the player can choose from are randomly selected one after another from a pool of possible actions. This pool of actions is generated based on the state of the map and upgrades. Once an action is selected, it is removed from the pool for this turn. This way, the options are always distinct.

The chance of an action being selected is dependent on a weight that is generated for each action individually. The higher the weight, the higher the chances. To be precise, the chance of this action being selected equals the actions weight divided by the sum of all actions weights. If the weight is 0 or less, the action will not occur in the pool.

When an upgrade applies to an action, the weight of that action increases by 1. Usually, actions start with a weight of 3.

# Upgrade Generation
The upgrades the player can choose from are randomly selected from a list of upgrades that is generated based on the type of upgrade and, depending on the upgrade, the amount of upgrades of that type that were already applied and/or the current stats of the action or creature that the upgrade applies to.

Life crystals (yellow plus) will give upgrades for treants, treantlings and druids. Growth crystals (green circle) will give upgrades for plant, spread and growth. Weather crystals (blue whirl) will give upgrades for rain, lightning and frost.

# Spawn Treant
This action allows the player to place a treant on the map. A treant can only be spawned in a spot where all tiles beneath it would be forests - a 2x2 forest. If no such spot exists, this action will not occur.

This action needs to be unlocked through an upgrade.

## Upgrades
described soon

# Spawn Treantling
This action allows the player to place a treantling on the map. A treantling can only be spawned on a forest tile. If no such tile exists, this action will not occur.

## Upgrades
described soon

# Spawn Druid
This action allows the player to place a druid on the map. A druid can only be spawned on a forest tile. If no such tile exists, this action will not occur.

## Upgrades
described soon

# Growth
This action increases the growth boost, which is added to the number of (growth steps)[https://github.com/TriffnixXIV/ForstForward/wiki/Advancement-Phases#phase-2-growth].

At the end of each round, the growth boost is halved and rounded down.

The number of growth steps is shown with the leaf on the right side of the screen and will have a green shadow when the growth boost exceeds 0.

## Upgrades
described soon

# Spread
This action tries to grow a number of trees around a forest. This action can only be performed on a forest tile. If no such tile exists, this action will not occur. The number of trees is shown with the action. "spread 230" will try to spread 230 trees around the forest tile.

When this action is performed, the trees will be tried to be placed as close to the forest as possible and, when distance is equal, as equally as possible. First, the tiles at distance 1 are checked, then, if trees are remaining, the trees at distance 2, and so on, using Manhattan distance. Each tile that is checked and already is a forest will remove one tree from the spread anyways.

Example: if a forest tile is only surrounded by plain tiles and "spread 60" is performed on it, each of the 4 tiles at distance 1 receives 10 trees to become a forest, leaving 20 more trees to be spread. Then, each of the 8 tiles at distance 2 receives 2 trees, leaving 4 trees which cannot be equally spread. Those 4 trees are randomly distributed among those 8 tiles, with each getting at most 1 more tree, leading to 4 tiles with 2 trees each and 4 tiles with 3 trees each.

Example 2: if a forest tile has 2 adjacent forest tiles and 2 adjacent plain tiles and otherwise only plain tiles exist and a "spread 40" is performed on it, each of the 2 plain tiles at distance 1 receive 10 trees, afterwards, the two adjacent forests cost 2 trees, leaving 18 trees. Those trees are then distributed among the 8 plain tiles at distance 2 as in the previous example, with 6 of those getting 2 trees each and 2 of those getting 3 trees each.

## Upgrades
described soon

# Plant
This action allows the player to place a number of forests on the map, with the number shown with the action. A forest can not be planted on a forest tile or a tile that has a build site or a house on it. If there are no spots to plant a forest, this action will not occur.

## Upgrades
described soon

# Rain
This action increases the rain duration by a number of rounds equal to the number shown with the action.

This actions weight is reduced by [rain duration / number], rounded down.

The rain duration is shown with the water droplet and will have a blue shadow if it's raining.

If rain boosts growth, no growth boost is active and it's raining, the number of growth stages (with the leaf on the right side of the screen) will have a blue shadow.

If rain boosts frost, no frost boost is active and it's raining, the frost number (with the snowflake on the right side of the screen) will have a blue shadow.

## Upgrades
described soon

# Summon Lightning
This action allows the player to make lightning strike the map. A lightning strike affects a 3x3 area and must hit at least one build site or house to be able to be placed. Houses and build sites in the corners of this area will lose 5 building progress, all other houses and build sites in this area will be destroyed - turned into plains.

This action can only occur when the number of lightning strikes is at least 1.

## Upgrades
described soon

# Frost
This action increases the frost boost, which is added to the frost level.  The frost level is subtracted from the villagers number of actions at the start of their advancement phase.

At the end of each round, the frost boost is halved and rounded down.

The frost level is the number shown with the snowflake on the right side of the screen and will have a blue-white shadow if the frost boost exceeds 0.

## Upgrades
described soon