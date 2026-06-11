# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SampleProfileInference.cpp

Source group: `group-006695-f855aeac6683`
Grouped report: `Docs/researches/groups/group-006695-f855aeac6683_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SampleProfileInference.cpp`

- Purpose: reconstruct block and edge flows from incomplete/imprecise sample profile data while enforcing CFG flow conservation and minimizing deviation from observed counts.
- Main architecture:
  - `MinCostMaxFlow` builds and solves a residual network over CFG-derived nodes/edges.
  - `FlowAdjuster` post-processes solved flow to join isolated positive-flow islands and rebalance unknown subgraphs.
  - `applyFlowInference(...)` initializes flows from weights, runs inference, extracts solved flows, then applies post-processing.
- Important symbols/configuration:
  - Hidden CLI knobs drive behavior and cost model: `sample-profile-even-flow-distribution`, `sample-profile-rebalance-unknown`, `sample-profile-join-islands`, and several `sample-profile-profi-cost-*` options.
  - `INF = 1<<50` is a large sentinel for infinite capacity/cost arithmetic margin.
  - `ProfiParams` controls even distribution, unknown handling, and block/jump adjustment costs.
- `MinCostMaxFlow` details:
  - Uses forward/reverse edges with residual capacity and negative reverse cost.
  - `findAugmentingPath()` is queue-based shortest-path search over residual edges with pruning based on non-negative-distance invariants.
  - If `EvenFlowDistribution` is enabled, it promotes a single shortest path into a shortest-path DAG via `identifyShortestEdges` + `findAugmentingDAG`, then pushes flow approximately evenly with `augmentFlowAlongDAG`.
  - Falls back to canonical path augmentation with `augmentFlowAlongPath`.
- `FlowAdjuster` details:
  - `joinIsolatedComponents()` finds blocks with positive flow unreachable from entry, then adds 1 unit of flow along a shortest entry-to-exit path through that island.
  - `rebalanceUnknownSubgraphs()` identifies acyclic unknown-only regions under a known root and redistributes outgoing flow evenly across non-ignored branches.
  - `ignoreJump(...)` filters zero-flow unlikely edges and some known-block exits during unknown-subgraph reasoning.
- Network construction/extraction:
  - `initializeNetwork(...)` splits each block into `Bin`/`Bout` nodes so block-count increase/decrease costs can be modeled separately from jump costs.
  - Dummy nodes `S/T/S1/T1` enable circulation and incorporation of preexisting weights.
  - `assignBlockCosts` / `assignJumpCosts` encode policy for entry blocks, zero-weight blocks, unknown-weight blocks, fallthrough edges, and unlikely blocks.
  - `extractWeights(...)` reconstructs jump flow from network arcs, then block flow as `max(in, out)`.
- Dependencies:
  - Relies on `FlowFunction`, `FlowBlock`, `FlowJump`, `ProfiParams` from the header.
  - Uses LLVM ADTs plus STL queues/sets/stacks/unordered sets.
- Risks / invariants:
  - Strong debug-time assumptions: entry block index must be 0, no parallel CFG edges, unknown-weight entities normally have zero input weight, and final flow must have no isolated positive-flow components.
  - `findShortestPath(..., AnyExitBlock)` mutates `Target` from sentinel to concrete exit and asserts a path exists.
  - Even-distribution mode uses fractional flow (`double`) then rounds to integers; correctness depends on the send-back phase restoring conservation.
  - Complexity can be high in worst case (`O(v(f) * m * n)` as documented), though intended practical behavior is better.
- Study notes:
  - This is not just interpolation; it is a costed optimization model plus heuristics for realism.
  - Unknown-subgraph rebalancing is structurally constrained: unique known sink at most, no unknown cycles, and branch filtering via `ignoreJump`.
