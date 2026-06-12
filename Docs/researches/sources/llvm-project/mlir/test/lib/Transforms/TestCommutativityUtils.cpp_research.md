# Research: sources/llvm-project/mlir/test/lib/Transforms/TestCommutativityUtils.cpp

## Purpose
Exercises MLIR commutativity utility rewrite patterns over functions.

## Important APIs/Data Structures
Defines `CommutativityUtils` pass and calls `populateCommutativityUtilsPatterns` into a `RewritePatternSet`.
Local definitions observed: `CommutativityUtils`.

## Control Flow
For each `func::FuncOp`, the pass populates commutativity patterns and applies them greedily.

## Dependencies
Depends on `mlir/Transforms/CommutativityUtils.h`, the test dialect, pass support, and greedy rewrite driver.
Includes/imports observed: `mlir/Transforms/CommutativityUtils.h`; `TestDialect.h`; `mlir/Pass/Pass.h`; `mlir/Transforms/GreedyPatternRewriteDriver.h`.

## Integration Points
Registered as `test-commutativity-utils` in the transform test library.

## Risks
The pass ignores `applyPatternsGreedily` failure status, so tests must rely on resulting IR rather than pass failure.

## Test/Build Signals
Lit tests run `mlir-opt -test-commutativity-utils` and FileCheck the normalized operand ordering.

Source length: 48 lines.
