# Research: sources/llvm-project/mlir/test/lib/Dialect/MemRef/TestComposeSubView.cpp

## Purpose
Defines a pass for testing composition of nested `memref.subview` operations.

## Important APIs/Data Structures
- `TestComposeSubViewPass` is the pass wrapper.
- `populateComposeSubViewPatterns` supplies composition rewrites.
- Uses greedy pattern application.

## Control Flow
The pass builds the compose-subview pattern set and applies it greedily to the operation.

## Dependencies
- Affine IR, MemRef compose-subview transforms, Pass support, and GreedyPatternRewriteDriver.

## Integration Points
- Registered by `registerTestComposeSubView()`.
- Built by `MLIRMemRefTestPasses`.

## Risks
- Subview composition must preserve offsets, sizes, and strides; dynamic values are easy edge cases.
- Greedy rewriting may compose multiple levels in a single pass.

## Test/Build Signals
Test signal is nested subviews collapsed into composed subviews.
