This page documents the branch `improved_integration`

### What's different from vanilla Leela?
When Vanilla Leela decides which edges in the search tree to extend, she traverses the tree from root and applies the CPUCT formula to decide which branch to go down, until a leaf is found and the edge is then extended, i.e. the node that represents the position that the move represented by the edge leads to is created, and unless that node is terminal or already in the cache the neural net is queried about that node.
This version of Leela combines that way of choosing edges to extend with another way: edges representing moves recommended by another engine are also extended.

A small fraction of all nodes in Leelas search tree are sent to an auxillary helper (via UCI), and the returned principal variation(s) are used to choose edges to extend in Leelas search tree. For the system to be effective, the auxillary helper should be a CPU-based engine, and Leela should be running on a GPU.

### How do Leela decide what nodes to ask the auxillary helper about?
The strategy for selecting nodes are under development. For now only nodes that are already in Leelas tree can be elected (note, however, that this does include nodes planted there as a result of an earlier query, but Leela must have choosen to visit those nodes so that their visit count exceedes the thresholds mentioned below).

For now these paths are used:
  * ~~When a new node is created at low depth, that node is directly queued to the helper.~~
  * When a node get a visit count above a threshold T, that node is queued.
  * All nodes present in Leelas PV(s) that either has depth less than 22 or has a visit count above 1/5 times the threshold T, get queued.
  * ~~The root node of the current position is queued (if it has edges).~~

The vast majority of the nodes qualifies via their visit count (10-50 times more nodes than via PV), ~~very few nodes come from root~~. The idea to add nodes created at low depth turned out to be not to be so good, and the implemention wasn't stable.


### What is the current status of this branch?
There are known issues, e.g. https://github.com/hans-ekbrand/lc0/issues/8 but it should be usable. Development is rather fast (new parameters are introduced, existing parameters get new meanings or are removed), and new versions are not well tested.

### Configuration
`AuxEngineFile` is the only required parameter that lacks a reasonable default setting, so that must be set.

The most important parameter is `AuxEngineIdealRatio` which determines how large proportion of all nodes in Leelas tree will come from the helper engine. To understand why a too high number here is damaging, understand that most nodes suggested by the helper will be crap compared to what Leela herself puts in her tree (since in all positions but the very tactical ones, Leelas policy is outstanding), but some rare nodes from the helper are truly golden. The ideal ratio is the ratio that does not distort Leelas regular play with too many crappy nodes, but allows enough nodes from the helper to actully help her when she needs it. The better the helper is, the higher you can afford to set this ratio. Personally I used values about 0.005, meaning that 1 node in 200 comes from the helper, 199 nodes of 200 comes from leela. (For high-end systems even lower values is probably good, since there is some overhead involved in putting in the nodes from the helper into leelas tree). Note that there is a hardcoded limit at 30 milliseconds on the minimum time given to the helper engine per query, which implies an upper bound on the IdealRatio: The effective ratio can not go above what will be achieved with the minimum query time, regardless of what you set the target ratio to be. You can get a sense for this limit by setting `AuxEngineVerbosity=5`, set `LogFile`, run a game, and study the logfile and look for "Summaries per move" at the end of the log.

### Where can I find windows binaries?
[https://ci.appveyor.com/project/hans-ekbrand/lc0](https://ci.appveyor.com/project/hans-ekbrand/lc0) has the latest commit. Note that it requires two mimalloc dlls in [the official Lc0 package](https://github.com/LeelaChessZero/lc0/releases/download/v0.28.1-rc1/lc0-v0.28.1-rc1-windows-gpu-nvidia-cuda-nodll.zip) to run.


