Actions are how the player influences the game. At the start of each turn, the player will be given two actions to choose one from. After the player has performed the action to its end, their turn ends and the advancement phases begin.

If any crystals are fully grown at the start of the players turn, these crystals are converted into upgrades that improve an action or creature for the rest of the run. For each fully grown crystal, the player will be given two upgrades to choose one from. The code for upgrade generation can be found [here](https://github.com/TriffnixXIV/ForstForward/blob/main/Source/Code/UpgradeFactory.gd)

# Action Generation
The actions the player can choose from are randomly selected one after another from a pool of possible actions. This pool of actions is generated based on the state of the map and upgrades. Once an action is selected, it is removed from the pool for this turn. This way, the options are always distinct.

The chance of an action being selected is dependent on a weight that is generated for each action individually. The higher the weight, the higher the chances. To be precise, the chance of this action being selected equals the actions weight divided by the sum of all actions weights. If the weight is 0 or less, the action will not occur in the pool.

When an upgrade applies to an action, the weight of that action increases by 1. Usually, actions start with a weight of 3.

# Spawn Treant
This action allows the player to place a treant on the map. A treant can only be spawned in a spot where all tiles beneath it would be forests - a 2x2 forest. If no such spot exists, this action will not occur.

## Upgrades


# Spawn Druid
This action allows the player to place a druid on the map. A druid can only be spawned on a forest tile. If no such tile exists, this action will not occur.

The weight of this action is always 3.

# Growth
This action increases the growth boost that is used to determine the number of advancement steps in the growth phase by the number shown with the action. "growth +3" will, for example, increase the growth boost by 3, thus also increasing the number of growth steps by 3.

The weight of this action is always 3.

The number that the growth boost is increased by equals [2 + (current round / 15)], rounded down. For example, in round 40, the action will be "growth +4" [= 2 + 2].

At the end of each round, the growth boost is halved, rounded down.

The number of growth stages is shown with the leaf on the right side of the screen and will have a green shadow when the growth boost exceeds 0.

# Spread
This action tries to grow a number of trees around a forest. This action can only be performed on a forest tile. If no such tile exists, this action will not occur. The number of trees is shown with the action. "spread 230" will try to spread 230 trees around the forest tile.

The weight of this action is always 3.

The number of trees equals [40 + 4 * current round]. For example, in round 6, the action will be "spread 64" [= 40 + 24].

When this action is performed, the trees will be tried to be placed as close to the forest as possible and, when distance is equal, as equally as possible. First, the tiles at distance 1 are checked, then, if trees are remaining, the trees at distance 2, and so on, using Manhattan distance. Each tile that is checked and already is a forest will remove one tree from the spread anyways.

Example: if a forest tile is only surrounded by plain tiles and "spread 60" is performed on it, each of the 4 tiles at distance 1 receives 10 trees to become a forest, leaving 20 more trees to be spread. Then, each of the 8 tiles at distance 2 receives 2 trees, leaving 4 trees which cannot be equally spread. Those 4 trees are randomly distributed among those 8 tiles, with each getting at most 1 more tree, leading to 4 tiles with 2 trees each and 4 tiles with 3 trees each.

Example 2: if a forest tile has 2 adjacent forest tiles and 2 adjacent plain tiles and otherwise only plain tiles exist and a "spread 40" is performed on it, each of the 2 plain tiles at distance 1 receive 10 trees, afterwards, the two adjacent forests cost 2 trees, leaving 18 trees. Those trees are then distributed among the 8 plain tiles at distance 2 as in the previous example, with 6 of those getting 2 trees each and 2 of those getting 3 trees each.

# Plant
This action allows the player to place a number of forests on the map, with the number shown with the action. A forest can not be planted on a forest tile or a tile that has a build site or a house on it. If there are no spots to plant a forest, this action will not occur.

The weight of this action is always 3.

The number of forests equals [2 + (current round / 5)], rounded down, and never exceeding the amount of spots that are available for planting a forest. Then, a random number of forests between [plant number - 10] and [plant number - 4] (with each not going below 0), is converted into a spread that the player can then perform after planting the remaining forests. This way, the plant action will never go above 10 forests. The amount of trees in the spread is equal to [number of converted forests * 20].

Example: in round 5, the action will always be "plant 3" [= 2 + 1], as none of the trees can be converted (because [plant number - 4] does not exceed 0).

Example 2: in round 20, the action can be either "plant 6" [= 2 + 4], "plant 5, then spread 20" [= 2 + 4 - 1 converted forest] or "plant 4, then spread 40" [= 2 + 4 - 2 converted forests]. 3 converted forests cannot occur as [plant number - 4 = 2] in this case.

# Rain
This action increases the rain duration by a number of rounds equal to the number shown with the action.

This actions weight is [3 - (rain duration / number)], rounded up.

The number of rounds that the rain duration is increased by is equal to [4 + (current round / 10)], rounded down. This number also influences the weight of this action, as shown above.

Example: in round 10, the action will be "rain +5" [= 4 + 1]. If the current rain duration was 10, the weight of this action would then be 1 [= 3 - (10 / 5)]. If the current rain duration was 4, the weight would be 3 [= 3 - (4 / 5) = 2.2, which would then be rounded up].

The rain duration is shown with the water droplet and will have a blue shadow if it's raining.

During rain, the number of growth stages is increased by 1. If no growth boost is active and it's raining, the number of growth stages (with the leaf on the right side of the screen) will have a blue shadow.

# Summon Lightning
This action allows the player to make lightning strike the map. A lightning strike affects a 3x3 area and must hit at least one build site or house to be able to be placed. Houses and build sites in the corners of this area will lose 5 building progress, all other houses and build sites in this area will be destroyed - turned into plains.

The weight of this action equals [3 + number of lightning strikes].

The number of lightning strikes equals the lesser of [2 + (rain duration / 3)], rounded down, and [number of villagers / 9], rounded down. This way, the more rain duration is left, the more lightning strikes can occur, as long as the village is large enough.

This action can only occur when the number of lightning strikes is at least 1.

If the number of lightning strikes is less than [number of villagers / 9], rounded down, this action will also include a rain action, increasing the rain duration by [3 + (current round / 15)]. This way, the rain duration can be gradually increased to approach the point where the number of lightning strikes becomes [number of villagers / 9], rounded down.

# Beer
This action increases the beer level. The beer level is the number shown on the right side of the screen with the purple blob and will have a purple shadow when exceeding 0. The beer level is subtracted from the villagers number of actions at the start of their advancement phase.

The weight of this action is always 3. 

The number that the beer level is increased by is equal to [6 + (current round / 10)], rounded down.

At the end of each round, the beer level is halved and rounded down.