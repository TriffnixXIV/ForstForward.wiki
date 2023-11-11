Each turn consists of the player turn and three advancement phases, where the map develops. Each of those phases consists of multiple advancement steps, which occur approximately every 0.25 seconds. This time increases when the game needs more time to process what happens during an advancement step, which is most noticeable in the villager phase when there are lots of villagers.

# Phase 1: Druids & Treants
In this phase, druids and treants perform their actions. In each advancement step, they will use one or more of their actions to, well, act. As soon as all druids and treants have used up all their actions, this phase concludes.
If there are no druids or treants, this phase is skipped.

# Phase 2: Growth
In this phase, the forest grows. In each advancement step, every forest tile tries to grow each adjacent tile by one tree (the tiles need to share an edge, a corner does not suffice). This way, houses can be destroyed, building progress can be undone, plains can turn into collections of trees, and collections of trees grow or turn into forests. If a tile, for example, has 3 trees and 3 adjacent forests, it will have 6 trees after one advancement step, then 9 after the next (if there are still 3 forests adjacent to the tile).

The number of advancement steps starts at 1. If it's raining, it is increased by 1. Then, the growth boost is added, which can be increased by the player using the "growth +x" action. The resulting number is shown with the leaf on the right side on the screen. If the number is increased by growth boost, the number has a green shadow, otherwise, if it's raining, the number has a blue shadow.

# Phase 3: Villagers
In this phase, villagers perform their actions. In each advancement step, they will use one or more of their actions to act. As soon as all villagers have used up all their actions, this phase concludes.

# End of advancement / end of round
After all phases are done, the following things happen:
* rain duration is decreased by 1
* beer level is halved and rounded down
* growth boost is halved and rounded down

Then, it's the players turn again.