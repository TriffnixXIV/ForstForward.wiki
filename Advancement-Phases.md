Each turn consists of the player turn and three advancement phases, where the map develops. Each of those phases consists of multiple advancement steps, which occur approximately every 0.25 seconds. This time increases when the game needs more time to process what happens during an advancement step, which is most noticeable in the villager phase when there are lots of villagers.

# Phase 1: Creatures
In this phase, [druids](https://github.com/TriffnixXIV/ForstForward/wiki/Druids), [treantlings](https://github.com/TriffnixXIV/ForstForward/wiki/Treantlings) and [treants](https://github.com/TriffnixXIV/ForstForward/wiki/Treants) (aka "creatures") perform their actions. In each advancement step, they will use one of their actions to, well, act. As soon as all creatures have used up all their actions, this phase concludes.
If there are no creatures, this phase is skipped.

# Phase 2: Growth
In this phase, the forest grows. In each advancement step, every forest tile tries to grow each adjacent tile by one tree (the tiles need to share an edge, a corner does not suffice). This way, houses can be destroyed, building progress can be undone, plains can turn into collections of trees, and collections of trees grow or turn into forests. If a tile, for example, has 3 trees and 3 adjacent forests, it will have 6 trees after one advancement step, then 9 after the next (if there are still 3 forests adjacent to the tile).

The number of growth steps is calculated using three numbers and is shown with the leaf on the right side on the screen. The growth minimum starts at 1 and can be increased through growth upgrades. If it is raining, this number is increased by the rain growth boost, which applies as long as it rains and can be increased through rain upgrades. Then, the growth boost is added, which can be increased by the player using the "growth +x" action. If the number is increased by growth boost, the number has a green shadow, otherwise, if it's raining and the rain growth boost exceeds 0, the number has a blue shadow.

# Phase 3: Villagers
In this phase, [villagers](https://github.com/TriffnixXIV/ForstForward/wiki/Villagers) perform their actions. In each advancement step, they will use one of their actions to act. As soon as all villagers have used up all their actions, this phase concludes.

# End of advancement / end of round
After all phases are done, the following things happen:
* rain duration is decreased by 1
* frost boost is halved and rounded down
* growth boost is halved and rounded down

Then, it's the players turn again.