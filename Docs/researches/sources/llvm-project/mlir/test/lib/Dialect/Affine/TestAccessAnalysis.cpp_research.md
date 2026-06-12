# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestAccessAnalysis.cpp

## Purpose
Implements `test-affine-access-analysis`, a FuncOp test pass that exercises affine access analysis and dependence-check utilities over affine load/store accesses.

## Important APIs/Data Structures
- `TestAccessAnalysis` is a pass wrapper over `func::FuncOp`.
- Uses affine loop/access analysis types from `LoopAnalysis.h`, `Analysis/Utils.h`, and `LoopFusionUtils.h`.
- A helper prints dependence and access information for operation pairs.

## Control Flow
The pass walks the function, collects affine memory operations, and invokes affine dependence/access utilities to print analysis results. It is observational rather than transformational.

## Dependencies
- Affine analysis utilities, affine loop-fusion utilities, Func dialect ops, and MLIR Pass support.

## Integration Points
- Registered by `registerTestAffineAccessAnalysisPass()`.
- Included in the Affine test pass CMake target alongside loop fusion/vectorization tests.

## Risks
- Output-sensitive tests can become brittle if diagnostic formatting or walk order changes.
- Analysis depends on affine structure; non-affine memory accesses are outside this pass scope.

## Test/Build Signals
Test signal is textual analysis output from the pass; build signal comes from linking affine analysis and loop fusion utilities.
