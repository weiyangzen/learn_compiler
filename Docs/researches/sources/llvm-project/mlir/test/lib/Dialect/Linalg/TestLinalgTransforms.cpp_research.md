# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestLinalgTransforms.cpp

## Purpose
Central test pass for a broad set of Linalg transformation patterns, including vector-transfer forwarding, pad decomposition, pack/unpack decomposition and simplification, extract-slice bubbling, operand/result erasure, and Winograd convolution transforms.

## Important APIs/Data Structures
- Options select each transform family: `test-patterns`, vector forwarding, pad/pack/unpack decomposition, extract-slice/fill swaps, erase-unused/erase-unnecessary, Winograd generation/decomposition, fold-into-pack/unpack, and pack/unpack simplification.
- Helper functions build `RewritePatternSet`s and call APIs such as `populateWinogradConv2DPatterns`, `populateDecomposeWinogradOpsPatterns`, `populateFoldIntoPackAndUnpackPatterns`, and `populateSimplifyPackAndUnpackPatterns`.
- Registers dependent Affine, Bufferization, MemRef, SCF, Linalg, Vector, and GPU dialects.

## Control Flow
`runOnOperation` is an option dispatcher. Most modes immediately build a targeted pattern set and apply it greedily to the current function. Fold-into-pack/unpack modes can both run in one invocation, with an optional control function that blocks folding into pack/unpack consumers when producers have multiple uses.

## Dependencies
- Affine, Arith, Bufferization, Func, GPU, Linalg, Vector dialects, Linalg pass/hoisting/transform/utils headers, PassManager, greedy rewrite driver, and LLVM SmallVector.

## Integration Points
- Registered by `registerTestLinalgTransforms()`.
- Acts as a high-density test hook for many independent Linalg transformation utilities.

## Risks
- Because many modes share one pass, option precedence matters; the first true early-return option prevents later modes from running.
- Greedy pattern application can change exact IR when pattern benefit/order evolves.
- The TODO notes an unused `test-decompose-linalg-pack` option, so tests relying on that option should be reviewed.

## Test/Build Signals
Test signals are mode-specific transformed Linalg/tensor/vector IR forms under `test-linalg-transform-patterns`.
