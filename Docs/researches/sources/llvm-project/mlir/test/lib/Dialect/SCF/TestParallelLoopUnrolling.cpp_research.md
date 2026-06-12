# Research: sources/llvm-project/mlir/test/lib/Dialect/SCF/TestParallelLoopUnrolling.cpp

## Purpose
Tests unrolling of `scf.parallel` loops with per-dimension factors.

## Important APIs/Data Structures
- Options include `unroll-factors`, `loop-depth`, and `annotate-loop`.
- Uses SCF parallel-loop utilities and an IR rewriter.

## Control Flow
The pass selects parallel loops by depth, applies unroll factors to their dimensions, and optionally emits annotations for test visibility.

## Dependencies
- Arith IR, SCF IR, SCF utils, Builders, Pass support, and PatternRewriter-related APIs.

## Integration Points
- Registered by `registerTestParallelLoopUnrollingPass()`.
- Built in `MLIRSCFTestPasses`.

## Risks
- Factor count must align with parallel-loop rank.
- Depth and annotation options change both whether and how IR is rewritten.

## Test/Build Signals
Test signal is expanded `scf.parallel` loop structure under the requested unroll factors.
