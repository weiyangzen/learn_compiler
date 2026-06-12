# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/LoopUnrollAndJam.cpp

## Purpose
This file implements a pass wrapper for affine loop unroll-and-jam. Unroll-and-jam unrolls an outer loop and interleaves the inner loop bodies to improve locality, register reuse, and operation-level parallelism.

## Important APIs/data structures
The pass class is `LoopUnrollAndJam`, derived from `AffineLoopUnrollAndJamBase`. It stores the `unrollJamFactor` option and delegates transformation to `loopUnrollJamByFactor`.

## Control Flow
`createLoopUnrollAndJamPass` maps `-1` to the default generated pass option and otherwise sets the requested factor. `runOnOperation` skips external functions, inspects the first operation in the entry block, and if that operation is an `AffineForOp`, applies `loopUnrollJamByFactor` to it. The pass currently only processes the outermost loop from the first loop nest in the function.

## Dependencies
The file depends on affine analysis declarations, loop analysis, affine IR, affine loop utilities, generated pass declarations, and function interfaces.

## Integration Points
The pass is exposed as an `InterfacePass<FunctionOpInterface>`. It is a focused wrapper around the affine loop utility and can be used in tests or simple pipelines where the first outer loop nest is the target.

## Risks
Scope is intentionally narrow: it only unroll-jams the first operation if it is an affine loop. Loops inside `affine.if` regions are not jammed, and the transformation requires inner bounds not to depend on the unroll-jammed loop. Unsupported cases are silently left unchanged.

## Test/build signals
Tests should cover first-nest transformation, non-loop first operation no-op behavior, external function skip, factor option behavior, inner-loop bound restrictions, and if/else non-jamming. Build coverage requires affine loop utilities.
