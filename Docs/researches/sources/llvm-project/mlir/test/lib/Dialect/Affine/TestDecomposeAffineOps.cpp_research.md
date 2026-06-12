# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestDecomposeAffineOps.cpp

## Purpose
Defines a test pass that decomposes affine operations into lower-level constructs using affine decomposition patterns.

## Important APIs/Data Structures
- `TestDecomposeAffineOps` is a FuncOp pass.
- Uses `populateDecomposeAffineOpsPatterns`/decomposition helpers from Affine transforms.
- Applies patterns with `applyPatternsGreedily`.

## Control Flow
The pass builds a `RewritePatternSet`, populates affine-decomposition patterns, and greedily rewrites the current function. It preserves the pass as a simple pattern driver.

## Dependencies
- Affine IR and transform utilities, Func dialect, PatternMatch, Pass support, and generic transform pass declarations.

## Integration Points
- Registered by `registerTestDecomposeAffineOpPass()`.
- Part of the Affine test pass library.

## Risks
- Greedy ordering can affect the exact decomposed IR, making FileCheck tests sensitive to canonicalization changes.
- The pass does not establish a full legality target.

## Test/Build Signals
Test signal is replacement of affine operations by decomposed forms when the pass is run.
