This page documents the branch `improved_integration`

### What's different from vanilla Leela?
When Vanilla Leela decides which edges in the search tree to extend, she traverses the tree from root and applies the CPUCT formula to decide which branch to go down, until a leaf is found and the edge is then extended, i.e. the node that represents the position that the move represented by the edge leads to is created, and unless that node is terminal or already in the cache the neural net is queried about that node.
This version of Leela combines that way of choosing edges to extend with another way: edges representing moves recommended by another engine are also extended.

A small fraction of all nodes in Leelas search tree are sent to an auxillary helper (via UCI), and the returned principal variation(s) are used to choose edges to extend in Leelas search tree. For the system to be effective, the auxillary helper should be a CPU-based engine, and Leela should be running on a GPU.

### How do Leela decide what nodes to ask the auxillary helper about?
The strategy for selecting nodes are under development. For now, **only nodes that are already in Leelas tree can be elected** (note, however, that this does include nodes planted there as a result of an earlier query, but in that case Leela must have choosen to visit those nodes so that their visit count exceedes the thresholds mentioned below).

For now these paths are used:
  * ~~When a new node is created at low depth, that node is directly queued to the helper.~~
  * When a node get a visit count above a threshold T, that node is queued.
  * All nodes present in Leelas PV(s) that either has depth less than 22 or has a visit count above 1/5 times the threshold T, get queued.
  * The root node of the current position is queued (if it has edges).

The vast majority of the nodes qualifies via their visit count (10-50 times more nodes than via PV), very few nodes come from root. The idea to add nodes created at low depth turned out to be not to be so good, and the implemention wasn't stable.


### What is the current status of this branch?
There are known issues, e.g. https://github.com/hans-ekbrand/lc0/issues/8 but it should be usable. Development is rather fast (new parameters are introduced, existing parameters get new meanings or are removed), and new versions are not well tested.

### Where can I find windows binaries?
[https://ci.appveyor.com/project/hans-ekbrand/lc0/builds/42046156/job/3bi45bhxo5y302rk/artifacts](https://ci.appveyor.com/project/hans-ekbrand/lc0/builds/42046156/job/3bi45bhxo5y302rk/artifacts) is a CUDA version of the latest commit. Note that it requires two mimalloc dlls in [the official Lc0 package](https://github.com/LeelaChessZero/lc0/releases/download/v0.28.1-rc1/lc0-v0.28.1-rc1-windows-gpu-nvidia-cuda-nodll.zip) to run.


