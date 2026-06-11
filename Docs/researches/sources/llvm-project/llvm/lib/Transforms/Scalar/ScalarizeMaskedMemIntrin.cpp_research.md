# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/ScalarizeMaskedMemIntrin.cpp

Source group: `group-006684-8bc89d7e70d8`
Grouped report: `Docs/researches/groups/group-006684-8bc89d7e70d8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/ScalarizeMaskedMemIntrin.cpp`
Purpose: function pass that lowers unsupported masked memory intrinsics into scalar IR/control-flow, one lane at a time. It covers `masked_load`, `masked_store`, `masked_gather`, `masked_scatter`, `masked_expandload`, `masked_compressstore`, and experimental vector histogram intrinsics.

Important symbols/configuration:
- `ScalarizeMaskedMemIntrinLegacyPass`, `ScalarizeMaskedMemIntrinPass`, `runImpl`: pass entrypoints for legacy and new PM.
- `optimizeBlock` / `optimizeCallInst`: scan calls and dispatch on intrinsic ID.
- `isConstantIntVector`: fast-path detector for fully constant masks.
- `adjustForEndian`: maps scalar bit tests to lane order on big-endian targets.
- Per-intrinsic helpers `scalarizeMaskedLoad/Store/Gather/Scatter/ExpandLoad/CompressStore/VectorHistogram`.
- Target legality gates via `TargetTransformInfo`: `isLegalMasked*`, `forceScalarizeMasked*`, `isLegalMaskedVectorHistogram`, plus `hasBranchDivergence`.

Dependencies:
- Heavy use of IR construction utilities: `IRBuilder`, `SplitBlockAndInsertIfThen`, `DomTreeUpdater`.
- Depends on `DataLayout` for endianness, lane alignment adjustment, and pointer arithmetic.
- Uses `VectorUtils::isSplatValue` for predicated load/store fast paths.
- Uses profile helpers `getExplicitlyUnknownBranchWeightsIfProfiled` for gather/scatter branches.

Integration role:
- This is a legalization/canonicalization pass between vector IR generation and target lowering. It preserves `TargetIRAnalysis`; tries to preserve `DominatorTreeAnalysis` with lazy DT updates.
- It scalarizes only fixed-width vectors; scalable vectors are explicitly rejected in `optimizeCallInst`.

Risks:
- Scalarization introduces many basic blocks and PHIs, so it can expand CFG size sharply.
- Semantics depend on careful flag selection around divergence: non-divergent targets may bitcast masks to scalar integers for better codegen, divergent targets fall back to per-lane `extractelement`.
- Alignment is reduced to `commonAlignment(vectorAlign, elementSize)` for scalar memory ops; mistakes here would silently miscompile.
- Histogram scalarization currently assumes void return and only the listed experimental intrinsic IDs.

Study notes:
- The file has three recurring lowering patterns: all-true shortcut, constant-mask straight-line scalarization, and variable-mask CFG expansion.
- `masked_expandload` / `masked_compressstore` are notable because the pointer advances only on active lanes, requiring pointer PHIs in the CFG.
- Gather/scatter preserve profile metadata conservatively by marking branch weights explicitly unknown rather than inventing VP-derived probabilities.
