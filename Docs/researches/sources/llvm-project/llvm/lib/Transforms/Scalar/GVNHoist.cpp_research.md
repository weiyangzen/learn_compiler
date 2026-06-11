# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/GVNHoist.cpp

Source group: `group-006673-4e9ce6764dbf`
Grouped report: `Docs/researches/groups/group-006673-4e9ce6764dbf_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVNHoist.cpp`
Implements `GVNHoistPass`, which hoists equivalent scalar expressions, loads, stores, and some calls from divergent branches to a common dominator, primarily for code-size reduction and sometimes latency/ILP wins. It relies on GVN-style numbering plus an ANTIC/CHI formulation over the inverse CFG rather than simple pairwise matching.

Important symbols/configuration:
- Knobs: `gvn-max-hoisted`, `gvn-hoist-max-bbs`, `gvn-hoist-max-depth`, `gvn-hoist-max-chain-length`.
- Candidate collectors: `InsnInfo`, `LoadInfo`, `StoreInfo`, `CallInfo`.
- `VNType` distinguishes equivalence classes; for loads it combines pointer VN with result type, for stores pointer VN with stored-value VN.
- `CHIArg`, `OutValuesType`, `InValuesType` model outgoing anticipable values on reverse-control edges.
- Main routines: `computeInsertionPoints`, `insertCHI`, `findHoistableCandidates`, `safeToHoistLdSt`, `makeGepOperandsAvailable`, `hoist`, `hoistExpressions`, `run`.

Dependencies/integration:
- Requires `DominatorTree`, `PostDominatorTree`, `AliasAnalysis`, `MemoryDependenceResults`, `MemorySSA`.
- Uses `MemorySSAUpdater` to move/remove accesses when hoisting loads/stores.
- Reuses `GVNPass::ValueTable` for expression numbering.
- New PM preserves dominator tree and MemorySSA on change.

Risks/limitations:
- Explicit policy disables scalar hoisting across side-effecting calls and disables standalone GEP hoisting (`HoistingGeps = false`) unless pulled along to support hoisted loads/stores.
- Safety checks reject paths with EH, address-taken/EH-pad blocks, memory-use interference, excessive path length, or unavailable operands.
- Hoisting depth and chain-length caps are compile-time guards that can leave opportunities behind.
- Memory hoisting depends on exact `MemorySSA` dominance reasoning and careful metadata/alignment merging; mistakes here would be semantic.

Study notes:
- The interesting idea is factoring reachability with CHI nodes at inverse dominance frontiers, so hoistability is tested once per value class instead of by repeated path queries.
- Loads/stores/calls are partitioned separately because legality differs sharply by memory behavior.
- When operands are unavailable, the pass can synthesize dominating GEP computations instead of abandoning the hoist.
