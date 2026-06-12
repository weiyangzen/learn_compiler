# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCImplicitData.cpp

## Purpose
Implements OpenACC implicit data attribute rules for live-in values of compute constructs and kernel environments. It creates data and privatization clause ops for values used inside regions without explicit mapping.

## Important APIs/data structures
The pass is `ACCImplicitData`. Key helpers include `isCandidateForImplicitData`, `getOriginalDataClauseOpForAlias`, `generateDataClauseOpForCandidate`, `generateImplicitDataOps`, `generatePrivateRecipe`, `generateFirstprivateRecipe`, `fillInBoundsForUnknownDimensions`, and ordering helpers for base references. It uses `MappableType`, `PointerLikeType`, `AliasAnalysis`, `DominanceInfo`, `PostDominanceInfo`, `OpenACCSupport`, and data clause op categories.

## Control Flow
`runOnOperation` walks module operations that are compute constructs or `acc.kernel_environment`, finds the visible default clause, and delegates to `generateImplicitDataOps`. That function skips `default(none)`, collects live-ins with `getUsedValuesDefinedAbove`, filters candidates, finds dominating data clauses, creates appropriate clause ops, fills dynamic bounds, rewrites region uses to the new ACC values, generates private/firstprivate recipes where needed, sorts data operands by base entity ordering, creates matching exit ops, and updates operand lists.

## Dependencies
Depends on OpenACC analysis/support, OpenACC utilities, AliasAnalysis, dominance analyses, FunctionInterfaces, ViewLikeInterface, and region utilities.

## Integration Points
Relies on dialect type interfaces to classify scalar versus aggregate and synthesize bounds/recipes. It feeds later data legalization, recipe materialization, verifier, and device lowering passes by making implicit data movement explicit.

## Risks
Unknown or uncategorized types are only debug-logged, so missing mappings can surface later. Alias reuse requires `AliasAnalysis::isMust`, which is conservative. `fillInBoundsForUnknownDimensions` assumes generated bounds are valid for the data clause. Ordering logic for partial entities and views is subtle and important for base-before-subobject mapping.

## Test/build signals
Tests should cover scalar parallel/serial firstprivate, scalar kernels copy, aggregates copy or present under `default(present)`, `default(none)`, deviceptr, existing dominating aliases, partial views, unknown dimensions, implicit reduction copy, and exit-op generation. It builds through `MLIROpenACCTransforms`.
