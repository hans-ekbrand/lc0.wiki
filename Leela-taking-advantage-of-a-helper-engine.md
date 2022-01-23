This page documents the branch ``

### What's different from vanilla Leela?
When Vanilla Leela decides which edges in the search tree to extend, she traverses the tree from root and applies the CPUCT formula to decide which branch to go down, until a leaf is found and the edge is then extended, i.e. the node that represents the position that the move represented by the edge leads to is created, and unless that node is terminal or already in the cache the neural net is queried about that node.
This version of Leela combines that way of choosing edges to extend with another way: edges representing moves recommended by another engine are also extended.

A small fraction of all nodes in Leelas search tree are sent to an auxillary helper (via UCI), and the returned principal variation(s) are used to choose edges to extend in Leelas search tree. For the system to be effective, the auxillary helper should be a CPU-based engine, and Leela should be running on a GPU.

### How do Leela decide what nodes to ask the auxillary helper about?
The strategy for selecting nodes is under development. For now only nodes that are already in Leelas tree can be elected (note, however, that this does include nodes planted there as a result of an earlier query, but Leela must have choosen to visit those nodes so that their visit count exceedes the thresholds mentioned below).

For now these paths are used:
  * ~~When a new node is created at low depth, that node is directly queued to the helper.~~
  * When a node get a visit count above a threshold T, that node is queued.
  * ~~All nodes present in Leelas PV(s) that either has depth less than 22 or has a visit count above 1/5 times the threshold T, get queued.~~
  * ~~The root node of the current position is queued (if it has edges, and the queue is empty).~~

That a node is in the queue does not guarantee that it will be queried. It might have become irrelevant (not playable due to the move(s) played after it was enqueued) before it made to the front of the queue, or it can have bad luck with sampling. When a node is picked from the queue, its current depth is calculated, and if that depth is less than the parameter `AuxEngineMaxDepth` then it is sent to the helper engine. If the depth is larger, then a random number [0, 1] is generated from the uniform distribution, and if this number is less than 1/depth, then the node is sent to the helper, if not, the node is enqueued again.

### Under what conditions can a helper engine improve Leelas play?
This remains to investigate. One important factor is of course the quality of the helper engine. If the goal is to get the most out of Leela, you should use the very best CPU-driven engine: Stockfish. If the goal is to win a tournament for engines, one would have to team up with a CPU-driven engine and participate as a single entity (and teaming up with Stockfish would not make sense, since that would kill the competition). In my testing I tend to use Berserk as the helper engine, and my goal is simply to beat vanilla lc0.
[present some results here]

### What is the current status of this branch?
It is still under development. The latest version has been merged with another interesting branch: Q-based move selection (and search), and the current plan is that these features should go together (both of them should be weaker on their own than the combination).

### Configuration
`AuxEngineFile` is the only required parameter that lacks a reasonable default setting, so that must be set.

`AuxEngineThreshold` This is the T refered to above.

`AuxEngineTime` Time (in milliseconds) for the query.

`AuxEngineMaxDepth` The depth below which queued nodes will unconditionally queried. At or above this depth, sampling (as described above), will be used to decide if the node will be queried or re-enqueued.

`AuxEngineVerbosity=6`, gives a reasonable amount of information about the auxillary helper stuff, values above 8 gives per node information which is only useful for debugging.

### Verbosity levels
`AuxEngineVerbosity` can take any integer value between 0 and 10.
1. Per match information + unusual events.
2. Per game information
3. Some per move information, useful to determine number of added nodes per move.
4. Rich per move information about the queues at the start and end of each move.
5. Rich per move information, useful to trace bugs related to locks or unusual order of execution.
9-10. Per evaluation information

### quirks
At really short time controls it can lose on time. For each helper instance it waits for `uciok`. When Leela has stopped search but not yet returned bestmove, it will not spawn new instances, but waiting for the last spawned one to reply `uciok` can take more time than Leela has (if the time control is super short).

### Where can I find windows binaries?
[https://ci.appveyor.com/project/hans-ekbrand/lc0](https://ci.appveyor.com/project/hans-ekbrand/lc0) has the latest commit. Note that it requires two mimalloc dlls in [the official Lc0 package](https://github.com/LeelaChessZero/lc0/releases/download/v0.28.1-rc1/lc0-v0.28.1-rc1-windows-gpu-nvidia-cuda-nodll.zip) to run.

