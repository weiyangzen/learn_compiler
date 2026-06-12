# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Transforms/CheckUses.cpp

## Purpose
Implements an expensive opt-in transform dialect analysis/pass that warns when a transform IR value may be used after an operation frees it on some control-flow path.

## Important APIs/data structures
`TransformOpMemFreeAnalysis` caches potential free effects per value in `freedBy`, plus reachable-block caches for forward and reverse CFG queries. `PotentialDeleters` represents either a live value or a list of operations that may delete it. The pass class is generated from `CheckUsesPassBase`.

## Control Flow
The analysis walks transform operations, collects `MemoryEffects::Free` effects on `TransformMappingResource`, and propagates deletion responsibility to containing transform operations. `isUseLive` analyzes an operand from its definition to its use, checking operations after the definition, operations before the use, and blocks on possible CFG paths. `CheckUsesPass::runOnOperation` then walks operands and emits warnings with notes at allocation and potential free sites.

## Dependencies
Depends on transform interfaces, `MemoryEffectOpInterface`, side-effect resources, block predecessor/successor APIs, and LLVM set utilities.

## Integration Points
Used as a debugging or verification pass for transform scripts. It relies on transform ops accurately declaring memory effects for handle allocation/free behavior.

## Risks
The analysis is intentionally conservative: it treats may-free on any possible path as a problem and does not distinguish must-free from may-free. Region-based control flow is only approximated, and operations without side-effect interfaces are assumed not to free transform values.

## Test/build signals
Tests should expect warnings, not hard failures. Good signals include cases with same-block use after free, nested-region frees, CFG cycles, and safe uses before free. Assertions in debug builds validate that definitions allocate transform mapping values.
