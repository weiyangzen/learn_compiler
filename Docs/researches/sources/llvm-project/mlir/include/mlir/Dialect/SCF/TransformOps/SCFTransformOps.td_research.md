# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/TransformOps/SCFTransformOps.td

## Purpose
Declares transform dialect operations that target SCF loops and conditionals.

## Important APIs/Data Structures
Defines pattern descriptor ops, conversion pattern descriptor ops, concrete `scf.for` handle type, and transform ops for forall-to-for, forall-to-parallel, parallel-to-nested-for, outlining, peeling, pipelining, promote-if-one-iteration, unroll, unroll-and-jam, coalesce, coalesce-nested, taking an assumed branch, and sibling loop fusion.

## Control Flow
Each transform consumes payload handles and applies a loop/branch rewrite, returning handles according to documented return modes. Many ops implement `TransformEachOpTrait`; failures are definite or silenceable depending on invalid payload, unsupported loop form, or failed transformation.

## Dependencies
Includes transform dialect definitions, transform interfaces/types, side-effect interfaces, and op base definitions.

## Integration Points
Generated op declarations are included by `SCFTransformOps.h` and implemented by SCF transform extension code. They bridge declarative transform scripts to SCF utility functions and passes.

## Risks
Handle consumption/production semantics are strict; returning the wrong number of handles is a failure. Some ops assume legality, such as sibling fusion independence, or support only specific loop kinds/results.

## Test/Build Signals
TableGen generation and transform op docs are build signals. Tests should parse transform IR, exercise each return mode, and verify failure behavior for non-SCF targets, mismatched bounds, unsupported shared outputs, or missing else branches.
