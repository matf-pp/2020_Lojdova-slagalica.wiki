Several algorithms are going to be compared for solving 3x3 (8) and 4x4 (15) Loyd puzzles. Following A* derivatives are compared:

* **Standard A***: Classic version of A* with Manhattan heuristics. It's expected to be slow on 4x4 puzzles.
* **Static weighting A***: Heuristics is multiplied with constant in order to make it more important. With larger weights, A* is expected to find solution faster but such solution doesn't have to be optimal.
* **Dynamic weighting A***: Similar to SWA* but with dynamic weight instead of static one. If weight decreases over time, A* will explore more promising states first and then switch to best-first search. It's expected to be the fastest.
* **Iterative deepening A***: Each search is bounded with threshold. In case `f` score of any state is greater than threshold, such state will not be processed further. Threshold is then increased in order to reach the final state. Aforementioned approach will most likely explore equivalent states which results in slow algorithm.

General idea is to find solution as fast as possible in case it exists. It's not necessary to find the most optimal one and our comparison will favor weighting variants.