# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.h

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.h`
- Purpose: declares the `SystemZTTIImpl` interface and backend-specific cost-model surface.
- Important symbols/config: stores `ST`, `TLI`, `LIBCALL_COST = 30`, and the helper `isInt128InVR()`. Declares overrides for scalar/vector costs, memory costs, reductions, and unrolling/peeling preferences.
- Dependencies/integration: inherits from `BasicTTIImplBase<SystemZTTIImpl>` and is constructed from `SystemZTargetMachine` per function.
- Risks: large override surface means backend behavior can drift from generic TTI if declarations and implementations diverge.
- Study notes: the header gives a good map of which optimizer decisions SystemZ customizes.
