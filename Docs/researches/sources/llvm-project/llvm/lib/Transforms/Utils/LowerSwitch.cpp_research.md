# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerSwitch.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerSwitch.cpp`
Purpose: lowers `switch` into a balanced binary tree of conditional branches, clustering adjacent cases with the same destination and exploiting range knowledge to reduce checks.

Important symbols/configuration:
- Data structures: `IntRange`, `CaseRange`, `CaseVector`, `CaseCmp`.
- `Clusterify` collects non-default cases, sorts them, and merges adjacent equal-destination cases into ranges.
- `NewLeafBlock` emits equality/range comparisons for a leaf and repairs successor/default phis.
- `SwitchConvert` recursively builds the binary search tree with signed pivot comparison and optional unreachable-gap tightening.
- `ProcessSwitchInst` coordinates case clustering, default reachability reasoning, bound inference via `computeKnownBits` and `LazyValueInfo`, default replacement when default is unreachable, and final CFG replacement.
- `LowerSwitch` walks blocks, rewrites switches, and deletes newly dead default blocks.

Dependencies:
- Uses `AssumptionCache`, `LazyValueInfo`, known-bits/range reasoning, CFG/phi helpers, and both legacy/new PM plumbing.

Integration role:
- Provides a generic fallback lowering for targets or stages that do not want to carry `switch` further down the pipeline.

Risks:
- PHI repair is intricate because multiple original switch edges can collapse or split; `FixPhis` correctness is central.
- Signed/unsigned reasoning is mixed deliberately in places; bounds and range compression rely on careful APInt semantics.
- The pass skips truly unreachable switch blocks to avoid leaving malformed successor phis.

Study notes:
- Read `Clusterify`, then `NewLeafBlock`, then `SwitchConvert`; that gives the full shape of the lowering.
- The “default unreachable” path is a notable optimization: it converts uncovered ranges into unreachable intervals and may pick the most popular case as the synthetic default.
