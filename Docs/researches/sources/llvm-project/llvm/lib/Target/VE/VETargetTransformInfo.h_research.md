# Research: sources/llvm-project/llvm/lib/Target/VE/VETargetTransformInfo.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VETargetTransformInfo.h`
- Purpose: VE-specific TTI implementation for vector legality, register widths/counts, reduction support, and misc cost/transform policy.
- Important symbols/configuration: helper predicates `getVectorElementType`, `getLaneType`, `isVectorLaneType`; `VETTIImpl` reports scalar register width `64`, but vector register counts/widths as `0` with TODOs; masked load/store/gather/scatter legality depends on supported lane types; supported reductions are limited to add/and/or/xor/smax; relative lookup tables are disabled.
- Dependencies/integration: constructed by `VETargetMachine::getTargetTransformInfo`; consults `VESubtarget` and `VETargetLowering`.
- Risks/study notes: multiple TODOs indicate vector TTI intentionally underreports hardware vector capability until vector isel is “stable”; this can materially affect mid-end vectorization decisions.
