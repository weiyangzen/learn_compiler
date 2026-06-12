# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestLoopPermutation.cpp

## Purpose
Provides an affine loop permutation test pass for verifying loop permutation utilities and validity checks.

## Important APIs/Data Structures
- Options include `permutation-map`/`permList` and `check-validity`.
- `permuteLoops` performs the loop-reordering transformation.
- Uses affine analysis utilities to validate requested permutations.

## Control Flow
The pass parses the requested permutation list, optionally checks validity for the discovered affine loop nest, and applies `permuteLoops`. Invalid permutations or failed transformations signal failure.

## Dependencies
- Affine analysis utilities, Affine IR, affine loop utilities, Pass support, and LLVM command-line option parsing.

## Integration Points
- Registered by `registerTestLoopPermutationPass()`.
- Runs inside the Affine test pass library for loop-nest transformation tests.

## Risks
- Tests can fail because of invalid command-line permutation data rather than transformation regressions.
- Permutation legality depends on perfect nesting and dependence properties.

## Test/Build Signals
Test signal is loop order change or an intentional diagnostic when `check-validity` rejects a permutation.
