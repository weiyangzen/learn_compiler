# Research: sources/llvm-project/mlir/lib/Transforms/ControlFlowSink.cpp

## Purpose
This file implements the control-flow sinking pass, which moves side-effect-free operations into conditionally executed regions where all their uses occur.

## Important APIs/data structures
`ControlFlowSink` derives from generated `impl::ControlFlowSinkPassBase`. It uses `RegionBranchOpInterface`, `DominanceInfo`, `isMemoryEffectFree`, `getSinglyExecutedRegionsToSink`, and `controlFlowSink`.

## Control Flow
The pass gets dominance analysis, walks all `RegionBranchOpInterface` operations, computes regions known to execute at most once, and calls `controlFlowSink`. The legality callback allows memory-effect-free operations. The move callback places sunk operations at the beginning of the target region entry block. The `numSunk` statistic is assigned from the utility result for each walked branch operation.

## Dependencies
It depends on dominance analysis, control-flow interfaces, side-effect interfaces, control-flow sink utilities, and generated pass declarations.

## Integration Points
Region-branch operations participate through `RegionBranchOpInterface`. The reusable sinking algorithm lives in `mlir/Transforms/ControlFlowSinkUtils.h`.

## Risks
The statistic is overwritten per branch walk rather than accumulated across all branch operations. Correctness depends on the utility identifying only regions where moving to the entry preserves execution semantics and dominance. Only memory-effect-free operations are considered by this wrapper.

## Test/build signals
Tests should cover sinking into singly executed regions, refusal for side-effecting ops, dominance preservation, nested region-branch ops, and statistic expectations. Build requires control-flow and side-effect interface libraries.
