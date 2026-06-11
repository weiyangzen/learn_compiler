# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.h

Source group: `group-006700-24c5992b68d0`
Grouped report: `Docs/researches/groups/group-006700-24c5992b68d0_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.h`
Purpose: public declarations for VPlan analyses: scalar type inference, ephemeral recipe collection, and register-usage/spill-cost estimation.

Important symbols/configuration:
- `VPTypeAnalysis` owns a `DenseMap<const VPValue *, Type *>` cache plus `LLVMContext`/`DataLayout` references from a `VPlan`.
- `collectEphemeralRecipesForVPlan` exposes the assume-only recipe discovery API.
- `VPRegisterUsage` stores `LoopInvariantRegs` and `MaxLocalUsers` keyed by target register-class ID and exposes `spillCost`.
- `calculateRegisterUsageForPlan` returns one `VPRegisterUsage` per candidate VF.

Dependencies:
- Includes `VPlan.h`, `TargetTransformInfo`, `DataLayout`, `Type`, and LLVM ADTs for maps/sets.
- Forward declarations keep most recipe/value classes opaque; implementation details stay in the `.cpp`.

Integration role:
- This is the analysis-facing contract for vectorizer passes and cost models that need VPlan type or register-pressure information.
- The API shape implies analyses are cheap to construct around a `VPlan`, but type caches are invalidated by VPlan mutation.

Risks:
- The header explicitly warns that `VPTypeAnalysis` caches become stale after plan modifications.
- Register-usage output is target-register-class keyed, so consumers must interpret it with the same `TTI` assumptions used during calculation.

Study notes:
- This header is thin but useful as the index of supported VPlan analyses.
- The separation between `LoopInvariantRegs` and `MaxLocalUsers` is important: unrolling affects them differently.
