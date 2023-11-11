Actions are how the player interacts with the map. At the start of each turn, the player will be given two actions to choose one from. After the player has performed the action to it's end, their turn ends and the advancement phases begin.

# Action Generation
The actions the player can choose from are randomly selected one after another from a pool of possible actions. This pool of actions is generated based on the state of the map and the current round. As the game progresses, actions become more and more potent. Once an action is selected, it is removed from the pool. This way, the options are always distinct.

The chance of an action being selected is dependent on a weight that is generated for each action individually. The higher the weight, the higher the chances. To be precise, the chance of this action being selected equals the actions weight divided by the sum of all actions weights. If the weight is 0 or less, the action will not occur in the pool.

# Spawn Treant
This action allows the player to place a treant on the map. A treant can only be spawned in a spot where all tiles beneath it would be forests. If no such spot exists, this action will not occur.

The weight of this action is equal to [(amount of villagers / 15) - amount of treants - 3], rounded down. For example, if there is no treant on the map and 60 villagers, the weight is 1 [= 4 - 0 - 3]. If there are 240 villagers and there are 3 treants, the weight is 10 [= 16 - 3 - 3].

# Spawn Druid
This action allows the player to place a druid on the map. A druid can only be spawned on a forest tile. If no such tile exists, this action will not occur.

The weight of this action is always 3.

# Growth
This action increases the growth boost that is used to determine the number of advancement steps in the growth phase by the number shown with the action. "growth +3" will, for example, increase the growth boost by 3, thus also increasing the number of growth steps by 3.

The weight of this action is always 3.
The number that the growth boost is increased by equals [2 + (current round / 15)], rounded down. For example, in round 40, the action will be "growth +4" [= 2 + 2].

At the end of each round, the growth boost is halved, rounded down.

# Spread
# Plant
# Rain
# Summon Lightning
# Beer