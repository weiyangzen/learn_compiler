# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.h`
- Purpose: declares the MIPS TTI implementation wrapper over `BasicTTIImplBase`.
- Important symbols/config: keeps `MipsSubtarget*` and `MipsTargetLowering*`; overrides `hasDivRemOp`, `isLSRCostLess`, and forces `getPartialReductionCost` to `InstructionCost::getInvalid()`.
- Dependencies/integration: instantiated by `MipsTargetMachine::getTargetTransformInfo`.
- Risks/study notes: returning invalid cost for partial reductions effectively disables target-specific support there; if vector reduction tuning is added later, this header is one of the integration points.
