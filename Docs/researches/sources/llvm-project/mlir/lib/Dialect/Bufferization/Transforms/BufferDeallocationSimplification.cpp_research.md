# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/BufferDeallocationSimplification.cpp

## Purpose
Implements analysis-driven simplification of `bufferization.dealloc` operations beyond what local canonicalization patterns can prove.

## Important APIs/data structures
Defines `BufferDeallocationSimplificationPass`. Helper analysis logic uses `BufferOriginAnalysis`. Patterns include `RemoveDeallocMemrefsContainedInRetained`, `RemoveRetainedMemrefsGuaranteedToNotAlias`, `SplitDeallocWhenNotAliasingAnyOther`, and `RetainedMemrefAliasingAlwaysDeallocatedMemref`.

## Control Flow
The pass constructs `BufferOriginAnalysis`, installs simplification and regular dealloc canonicalization patterns, then applies them greedily with normal region simplification. Patterns use same-allocation information to drop dealloc operands already retained, remove retained operands guaranteed not to alias deallocation candidates, split non-aliasing dealloc operands into smaller dealloc ops, and replace retained result conditions with constant true when an always-deallocated must-alias exists.

## Dependencies
Depends on Bufferization IR, `BufferViewFlowAnalysis`, generated pass definitions, Func, MemRef, matchers, and greedy pattern rewriting.

## Integration Points
Runs after ownership-based deallocation in the default deallocation pipeline and before lowering deallocations. It also reuses `populateDeallocOpCanonicalizationPatterns` from Bufferization ops.

## Risks
Alias uncertainty must block rewrites; otherwise deallocation conditions for retained memrefs can be miscomputed. The pass intentionally avoids aggressive region simplification that could invalidate the alias analysis built before rewriting.

## Test/build signals
Build depends on `MLIRBufferizationPassIncGen`. Tests should cover each pattern's alias/may-alias/no-alias cases, interaction with `memref.extract_strided_metadata`, and pipeline output after ownership deallocation.
