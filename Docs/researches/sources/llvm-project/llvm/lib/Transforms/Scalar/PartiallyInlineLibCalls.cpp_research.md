# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/PartiallyInlineLibCalls.cpp

Source group: `group-006681-c30603f55418`
Grouped report: `Docs/researches/groups/group-006681-c30603f55418_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/PartiallyInlineLibCalls.cpp`
- Purpose: partially inline a fast path for selected libcalls, currently only `sqrt`/`sqrtf`, so common cases can use native instructions while preserving the libcall fallback for exceptional cases.
- Important symbols: `optimizeSQRT`, `runPartiallyInlineLibCalls`, `PartiallyInlineLibCallsPass`, and `PartiallyInlineLibCallsLegacyPass`. The visible debug gate is `PILCounter`.
- Transformation shape: for a `sqrt(x)` call that is not already readonly, split the block after the call, keep the original call as the fast path after marking it `doesNotAccessMemory`, add a conditional branch testing the result/input (`fcmp ord` or `x >= 0` depending on TTI cost), clone the original libcall into the slow path, and merge with a PHI.
- Dependencies/config: uses `TargetLibraryInfo` to recognize supported libcalls, `TargetTransformInfo` for `haveFastSqrt` and compare-cost selection, optional `DominatorTree` updates via `DomTreeUpdater`, `OptimizationRemarkEmitter`, and optional branch-weight metadata through `MDBuilder`.
- Integration role: a scalar profitability pass that rewrites well-known library calls into CFG form the backend can lower efficiently; supports both new and legacy PM pipelines and preserves dominator-tree analysis when it runs.
- Risks/limitations: visible implementation handles only `sqrt`/`sqrtf`; it skips `nobuiltin`, strict-FP, and `musttail` calls; it assumes the non-libcall path is likely when profile metadata is available; and if the call is already `onlyReadsMemory`, the pass intentionally does nothing because backend lowering is expected to be sufficient.
