# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.cpp`
- Purpose: defines which generic GlobalISel operations/types are legal on PowerPC and how illegal ones should be mutated or lowered.
- Important symbols: `isRegisterType` predicate and the `PPCLegalizerInfo` constructor’s `getActionDefinitionsBuilder` chains for constants, extensions, integer/FP arithmetic, loads/stores, bitcasts, branches, intrinsics, and constant pools.
- Dependencies: GlobalISel legality DSL (`LegalizeActions`, `LegalizeMutations`, `LegalityPredicates`) and PowerPC subtarget context.
- Integration: this is the target legality contract consumed before instruction selection.
- Risks: the legality model is clearly PPC64-oriented: pointer type is fixed to `LLT::pointer(0, 64)` and only 32/64-bit scalar mem ops are declared. Unsupported operations will fall out quickly.
- Study notes: vector legality is narrow but explicit: legal fixed vectors are `v16i8`, `v8i16`, `v4i32`, `v2i64`, and `G_BITCAST` is broadly allowed then lowered.
