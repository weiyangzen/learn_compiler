# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CodeLayout.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeLayout.cpp`
- Purpose: implements two layout heuristics for ordering CFG/call-graph nodes: ExtTSP for basic blocks and CDSort for function clustering, both aiming to improve cache locality.
- Important symbols: `NodeT`, `JumpT`, `ChainT`, `ChainEdge`, `MergeGainT`, `mergeNodes`, `ExtTSPImpl`, `CDSortImpl`, public entry points `computeExtTspLayout`, `calcExtTspScore`, `computeCacheDirectedLayout`.
- Key configuration: many hidden `cl::opt`s tune weights/distances/chain sizes, including `enable-ext-tsp-block-placement`, `ext-tsp-*`, `cdsort-*`, `MaxChainSize`, `ChainSplitThreshold`, `MaxMergeDensityRatio`. ExtTSP distinguishes forward/backward/fallthrough and conditional/unconditional jumps.
- Dependencies: uses only lightweight support/ADT headers plus `CodeLayout.h`; it is algorithmic and largely independent of IR mutation. Inputs are arrays of node sizes/counts and edge counts/offsets.
- Integration role: reusable utility for higher-level block placement and function reordering passes. It converts profile-derived graph data into a new order while preserving entry node position for ExtTSP.
- Risks: heuristic quality depends heavily on profile accuracy and tuning constants. Caching of merge gains and chain-edge mutation must stay coherent; otherwise ordering quality or determinism can regress. Entry preservation and chain size limits are explicit invariants.
- Study notes: follow `run()` in each implementation. For ExtTSP, understand three passes: forced-pair merge, profitable hot-chain merging, then cold-chain cleanup. For CDSort, focus on the priority-queue merge loop and the combined frequency/distance gain formula.
