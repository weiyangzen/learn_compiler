# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOMemOPSizeOpt.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOMemOPSizeOpt.cpp`
- Purpose: consumes memop size value-profile metadata to specialize dynamic-size `memcpy`/`memset`/`memcmp`/`bcmp` calls into guarded constant-size versions for hot lengths.
- Important configuration: thresholds for minimum count, percent profitability, max versions, optional count scaling by BB frequency, enable/disable memcmp/bcmp optimization, and max optimizable size. `memmove` is explicitly excluded.
- Important symbols: `MemOp` wrapper, `MemOPSizeOpt` visitor, `isProfitable`, `getScaledCount`, and `PGOMemOPSizeOptImpl`. It reads `IPVK_MemOPSize` value-profile records via `getValueProfDataFromInst`.
- Dependencies/integration: uses `BlockFrequencyInfo` for optional scaling, `OptimizationRemarkEmitter` for optimization remarks, `DominatorTree`/`SplitBlock`/`DomTreeUpdater` for CFG rewriting, and `setProfMetadata` to preserve branch probabilities on the generated size switch.
- Behavior details: splits one memop site into `switch(size)` with cloned constant-size cases plus default path, merges return values with a PHI when needed, and rewrites remaining value-profile metadata to keep only unpromoted sizes.
- Risks/study notes: profitability is heuristic and profile-driven; scaling requires usable BFI; transformation increases CFG size and version count. Good file to study for how LLVM turns value profiling into late IR specialization.
