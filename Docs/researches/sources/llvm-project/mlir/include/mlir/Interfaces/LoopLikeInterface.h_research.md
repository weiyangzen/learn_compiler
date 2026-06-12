# Research: sources/llvm-project/mlir/include/mlir/Interfaces/LoopLikeInterface.h

## Purpose
This header exposes C++ declarations and helper templates for loop-like operations. It supports generated `LoopLikeOpInterface` declarations, verifier integration, a parallel-region trait, and loop-jamming style block gathering.

## Important APIs/Data Structures
Important declarations are `NewYieldValuesFn`, `detail::verifyLoopLikeOpInterface`, `OpTrait::HasParallelRegion`, and `JamBlockGatherer<OpTy>`. `NewYieldValuesFn` computes additional yielded values for loop rewrites, and `JamBlockGatherer` collects maximal sub-blocks that do not include a target op type.

## Control Flow
Generated loop interface code calls the detail verifier. Rewrites use `NewYieldValuesFn` callbacks when adding iter operands/yields. `JamBlockGatherer` recursively walks regions and blocks, skipping terminators, gathering non-`OpTy` runs and descending into nested `OpTy` operations.

## Dependencies
The header includes `mlir/IR/OpDefinition.h` and forward-declares `RewriterBase`. It relies on generated `LoopLikeInterface.h.inc` and MLIR block/region traversal APIs.

## Integration Points
Loop-invariant code motion, loop promotion, loop jamming, buffer hoisting, and loop-carried variable rewrites use this interface and helper infrastructure. `HasParallelRegion` marks region semantics relevant to transformations.

## Risks
`JamBlockGatherer` asserts that blocks are non-empty and terminated, so it must run only on valid regions. Parallel-region semantics can make otherwise legal buffer hoisting unsafe. Missing verifier linkage or incorrect loop-carried variable implementations can break generic loop rewrites.

## Test/Build Signals
Tests should cover verifier linkage, parallel-region trait verification, additional-yield rewrites, and block gathering with nested target operations. Build success requires generated interface code and verifier implementation.
