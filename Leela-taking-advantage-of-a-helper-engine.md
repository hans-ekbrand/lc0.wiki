(This page documents the latest branch: `helper_attention`, the recommended net to use is BT2 3250000)

### What's different from vanilla Leela?
When Vanilla Leela decides which edges in the search tree to extend, she traverses the tree from root and applies the CPUCT formula to decide which branch to go down, until a leaf is found and the edge is then extended, i.e. the node that represents the position that the move represented by the edge leads to is created, and unless that node is terminal or already in the cache the neural net is queried about that node.
This version of Leela combines that way of choosing edges to extend with other ways: 
1. edges representing moves recommended by another engine are also extended. A principal variation (PV) from the helper can be added to Leelas search tree in one go.
2. Leela is forced to visit the first node after a divergence between Leelas PV and the PV of the helper.
3. Leela is forced to visit interesting nodes in the PV of the helper (after the first divergence).

(1) A small fraction of all nodes in Leelas search tree are sent to an auxillary helper (via UCI), and the returned principal variation(s) are used to choose edges to extend in Leelas search tree. For the system to be effective, the auxillary helper should be a CPU-based engine, and Leela should be running on a GPU.

(2) Is based on comparison between the PV of Leela and the PV of a helper instance exploring the root position. At the point of their first divergence two helper instances are started, and depending on the evaluations of these two helper instances, Leela is forced to visit the first node in the helpers PV after the first divergence. If the helper instance that start from Leelas preferred node after the divergence evaluates that position higher than the helper instance starting from the node preferred by the root-exploring helper after the divergence, then only a few visits are forced, but if the helper prefers its own line, then more visits are forced to that node. The forced visits are distributed with Leelas usual algorithm, MCTS with CPUCT.

### How do Leela decide what nodes to ask the auxillary helper about?
The strategy for selecting nodes is under development.

For now these paths are used:
1. The root node of the current position.
2. Any node preferred by Leela in position where the the helper engine recommends another move.
3. Any node at a divergence between Leelas PV and the MiniMax path through Leelas search tree.

Since the root node is always known, one helper instance is immediately started that explores the root node.
That instances starts to emit principal variations, and when any principal variation is based on a search depth of at least 15, then the program starts to act on them, by checking of the edges they represent are present in Leelas search tree, and if they are not, then those edges, and their corresponding nodes, are created, and sent to the NN for evaluation.
When checking if a the moves in a principal variation is in Leelas search tree, the program also checks if the recommended moves are the moves preferred by Leela. If Leela at any point from root to where the PV ends (TODO: only check from where the PV starts, don't check from root) prefers another move, that move is selected, as stated by path (2) above. When a node is selected it is put in a queue.

That a node is in the queue does not guarantee that it will be queried. It might have become irrelevant (not playable due to the move(s) played after it was enqueued) before it made it to the front of the queue, or it can have bad luck with sampling. When a node is picked from the queue, its current depth is calculated, and if that depth is less than the parameter `AuxEngineMaxDepth` then it is sent to the helper engine. If the depth is larger, then a random number [0, 1] is generated from the uniform distribution, and if this number is less than 1/depth, then the node is sent to the helper, if not, the node is enqueued again.

### Instances, AuxEngineOptions and AuxEngineOptionsOnRoot
There are ways to turn off different paths (more to come here).
The first instance of the helper engine will only ever explore the root position. And AuxEngineOptionsOnRoot governs the settings this instance will use (first and foremost: how many threads it should use). All other instances get queries about nodes deeper in leelas search tree, and they ignore AuxEngineOptionsOnRoot and instead take their settings from AuxEngineOptions. For these queries it is probably better to have many running in parallel than one running with many threads.

So, the reason there are two separate AuxEngineOptions is that there are two different tasks for two different class of helpers. The explore root task offers a second opinion on the children of root, and the in-tree task helps to confirm/refute the branches Leela consider most important.

### Under what conditions can a helper engine improve Leelas play?
In general, whenever the CPU is partly idle during Leelas search, that CPU resource can be used. The more idle CPU time, the more potential gain. I guess that at least 2 idle threads must be available for the helper to gain anything.

Another important factor is of course the quality of the helper engine. If the goal is to get the most out of Leela, you should use the very best CPU-driven engine: Stockfish. If instead the goal is to win an official tournament for engines, one would have to team up with a CPU-driven engine and participate as a single entity (and teaming up with Stockfish would not make sense, since that would kill the competition). In my testing I tend to use Berserk as the helper engine, and my goal is simply to beat vanilla lc0.

Here is the results from a match using the opening book from TCEC 21, using a large, strong and slow net, 780107, on a rather weak GPU (GTX 1060) with a poorly performing CPU (Intel(R) Pentium(R) CPU G4400 @ 3.30GHz, only two cores). The average nodes per move were 1270 for lc0 master and 1016 for lc0 + berserk (minibatch size was 32 for both players). The helper was berserk version 8.
```
   # PLAYER           :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)
   1 lc0 + berserk    :  2315.8   20.6    54.5     100    54      93
   2 lc0 master       :  2284.2   20.6    45.5     100    46     ---
```
Configuration for this match:

```
AuxEngineInstances=2
AuxEngineOptions="Hash=32;Threads=1"
AuxEngineOptionsOnRoot="Hash=128;Threads=1"
```
The average number of queries evaluated by the helper was 6.2 per move and the proportion of nodes added by the helper in leelas search tree was 0.095, ie almost one node in 10 (which is a large portion, only possible because this is such a slow GPU).


### What is the current status of this branch?
It is still under development, but should be stable enough for private use (for official engine tournaments, I'd like to see some more testing on high end systems). The latest version has been merged with another interesting branch: Q-based move selection (and search), and the current plan is that these features should go together (both of them should be weaker on their own than the combination).

### Configuration
### Ad hoc notes about configuration that seems good
```
`MinibatchSize = 50`
`MaxPrefetch = 0`
`QBasedMoveSelect = true`
`OverridePUCTNodeBudgetThreshold = 0.3`
`MoveSelectionVisitsScalingPower = 0.4`
`QuiescienceDeltaThreshold = 0.2`
`QuiesciencePolicyThreshold = 1`
`AuxEngineInstances = 4`
`AuxEngineForceVisitsRatio = 0.30`
`AuxEngineForceVisitsRatioMiniMax = 0.0`
`AuxEngineForceVisitsInferiorLine = 0.04`
`AuxEngineForceVisitsSecondDivergence = 0.06`
`AuxEngineTime = 100`
`AuxEngineMaxDepth = 99`
```
#### Required configuration
`AuxEngineFile` is the only required parameter that lacks a reasonable default setting, so that must be set. It is the path to the helper engine file, e.g. "C:\\Stockfish\SF14_1.exe".
There are two features that must be inactivated:
```
SolidTreeThreshold=200000000
TwoFoldDraws=false
```
#### Important configuration
Parameters in this section need to be set according to the CPU resourses available on the local system. The defaults may work, but it is highly likely that you can get higher playing strength with parameter settings that are based on information about the local CPU.

Take the number of idle CPU threads during normal Lc0 search and subtract by one and divide by three. Use this number to the `threads` parameter in the string `AuxEngineOptionsOnRoot`.

First a low end system with only 4 spare threads
```
AuxEngineInstances=4
AuxEngineOptions="Hash=256;Threads=1"
AuxEngineOptionsOnRoot="Hash=512;Threads=1"
```
The three special instances all use the "AuxEngineOptionsOnRoot" option will thus use a cache of size 512 MB and one thread, fourth instance will use a smaller cache and explore nodes deeper in the search tree.

The second example is for a system with 32 threads, of which we spare 4 for Leelas ordinary tasks, which leaves 28 threads for the helper. 27 of these will be used by the three special instances, which will have 9 threads each.
```
AuxEngineInstances=4
AuxEngineOptions="Hash=256;Threads=1"
AuxEngineOptionsOnRoot="Hash=512;Threads=9"
```

#### Optional configuration
For the remaing parameters, the defaults should be reasonable, so manual configuration is not needed.

`AuxEngineThreshold` This is probably not a good way of selecting nodes to query the helper about, so set it to something really high.
`AuxEngineTime` Time (in milliseconds) for the query. 100 is probably a reasonable value.
`AuxEngineMaxDepth` The depth below which queued nodes will unconditionally queried. At or above this depth, sampling (as described above), will be used to decide if the node will be queried or re-enqueued. In practice I inactivate this by setting it to 99.
`AuxEngineVerbosity`, 2 will give a reasonable amount of information about the auxillary helper stuff per batch, while values above 8 gives per node information which is only useful for debugging. For now 2 spams the log a bit.

### Verbosity levels
`AuxEngineVerbosity` can take any integer value between 0 and 10.
1. Per match information + unusual events.
2. Per game information
3. Some per move information, useful to determine number of added nodes per move.
4. Rich per move information about the queues at the start and end of each move.
5. Rich per move information, useful to trace bugs related to locks or unusual order of execution.
9-10. Per evaluation information

### Quirks
`go ponder` is not yet supported.

When playing ultra-bullet games, use only the root-exploring instance, by setting `AuxEngineInstances=1`, which will also inactivate the node selection and node queue handling. Too many instances will make Lc0 lose on time.

### Installation
Where can I find windows binaries?
[https://ci.appveyor.com/project/hans-ekbrand/lc0](https://ci.appveyor.com/project/hans-ekbrand/lc0) has the latest commit. Note that it requires two mimalloc dlls in the official Lc0 package https://github.com/LeelaChessZero/lc0/releases/download/v0.28.2/lc0-v0.28.2-windows-gpu-nvidia-cuda-nodll.zip to run.

If your GPU is not supported by the Leelas CUDA enhancements, then you have to get the CUDNN version of the the official package: https://github.com/LeelaChessZero/lc0/releases/download/v0.28.2/lc0-v0.28.2-windows-gpu-nvidia-cudnn-nodll.zip.
And you need these files from the official Leela package: cublas64_100.dll, cudart64_100.dll, cuda64_7.dll

