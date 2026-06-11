# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp

Source group: `group-006702-73aa5420583d`
Grouped report: `Docs/researches/groups/group-006702-73aa5420583d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp`

Purpose: implements VPlan recipe behavior for LLVM loop vectorization, covering three core concerns visible here: recipe classification (`mayReadFromMemory`, `mayWriteToMemory`, `mayHaveSideEffects`, speculative safety), IR emission (`execute`/`generate` methods that lower recipes into LLVM IR via `IRBuilder`), and target-aware costing (`computeCost` using `TargetTransformInfo` through `VPCostContext`).

Important symbols/configuration:
- `VPRecipeBase`: common mechanics for insertion/removal/movement in `VPBasicBlock`, memory/side-effect queries, generic `cost()` wrapper, and `isPhi()`.
- `VPInstruction`: central generic recipe for many scalar/vector IR-like ops. Key methods are `getNumOperandsForOpcode`, `generate`, `execute`, `computeCost`, `opcodeMayReadOrWriteFromMemory`, `usesFirstLaneOnly`, and `usesFirstPartOnly`.
- `VPIRFlags` and `VPIRMetadata`: carry semantic flags/metadata across recipe transformations; validity is guarded by `flagsValidForOpcode`/`hasRequiredFlagsForOpcode`, with debug printing support.
- Widening/scalarization recipes: `VPWidenRecipe`, `VPWidenCastRecipe`, `VPWidenCallRecipe`, `VPWidenIntrinsicRecipe`, `VPWidenMemIntrinsicRecipe`, `VPReplicateRecipe`, `VPWidenLoad/Store{,EVL}Recipe`, `VPInterleave{,EVL}Recipe`, `VPWidenGEPRecipe`.
- Phi/recurrence/reduction recipes: `VPPhi`, `VPIRPhi`, `VPFirstOrderRecurrencePHIRecipe`, `VPReductionPHIRecipe`, `VPReductionRecipe`, `VPReductionEVLRecipe`, `VPExpressionRecipe`.
- Debug/config hooks: `LV_NAME`, `DEBUG_TYPE`, and `ForceTargetInstructionCost` handling inside `VPRecipeBase::cost()`.

Dependencies:
- Heavy integration with VPlan internals: `VPlan.h`, `VPlanAnalysis.h`, `VPlanHelpers.h`, `VPlanPatternMatch.h`, `VPlanUtils.h`, `LoopVectorizationPlanner.h`.
- LLVM IR construction and analysis APIs: `IRBuilder`, `Instruction`, `Intrinsic`, `Type`, `BasicBlock`, `Function`, `DebugLoc`, `FastMathFlags`.
- Costing and legality context: `TargetTransformInfo` via `VPCostContext`, `PredicatedScalarEvolution`, `Loop`, `DataLayout`, recurrence helpers from `RecurrenceDescriptor`.
- Utility matchers and helpers are used throughout (`match`, `m_...`, `vputils::...`) to derive scalarization, reversals, mask structure, and reduction patterns.

Integration role:
- This file is the execution/costing layer between VPlan IR and emitted LLVM IR. Planner/transforms can build or mutate recipes elsewhere; this file decides how those recipes actually materialize and how expensive they are assumed to be.
- It also bridges old and new vectorizer logic: several places explicitly fall back to legacy cost behavior (`Ctx.getLegacyCost`, comments about legacy model retirement, skipped cost computation, emulated mask hacks).
- EVL and scalable-vector support are integrated directly into several recipes (`ExplicitVectorLength`, `vp_load/store/gather/scatter`, EVL reductions/interleaves), making this file central for modern tail-folding paths.

Risks and sharp edges:
- Cost-model incompleteness is explicit. Many opcodes still return `0`, `Invalid`, or fall back to legacy costing; comments repeatedly note transitional behavior.
- Scalable-vector support is partial. Examples: `VPReplicateRecipe` rejects many scalable cases, interleave gap masking is unsupported for scalable vectors, `ExtractPenultimateElement` can return invalid cost for `vscale x 1`.
- Semantics depend on exact flag/metadata propagation. Bugs here would silently affect `nuw/nsw`, exactness, GEP nowrap, fast-math, predicate choice, and reduction ordering.
- Several execution paths rely on strong structural assumptions and `assert`s: recipe parentage, operand counts, region shape, specific intrinsic signatures, and type inference matching generated IR.
- Some recipes mutate or reuse underlying IR state in subtle ways, e.g. `ResumeForEpilogue` setting underlying values as a workaround, `VPExpressionRecipe` cloning/internalizing recipes, `VPIRPhi` patching existing PHIs.

Study notes:
- Read this file in clusters: base recipe traits, `VPInstruction`, widening recipes, memory recipes, reductions/recurrences, then interleave handling.
- `VPInstruction::generate()` is the best map of supported VPlan-specific pseudo-opcodes and how they lower.
- `computeCost()` implementations are as important as `execute()`: many transformation decisions depend on these TTI queries and special-case heuristics.
- `usesFirstLaneOnly`/`isSingleScalar`/`isVectorToScalar` are critical conventions; they determine whether `State.get/set` treat a value as vector, scalar first-lane, or scalarized-per-lane.
- Interleave and memory recipes are the densest ABI/codegen-relevant parts here: masking, alignment attrs, reverse handling, gather/scatter selection, and pointer/address casting all happen locally.
