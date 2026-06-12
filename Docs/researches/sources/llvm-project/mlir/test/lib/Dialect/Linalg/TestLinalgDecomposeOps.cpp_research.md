# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestLinalgDecomposeOps.cpp

## Purpose
Provides a pass for testing decomposition of Linalg operations using Linalg transform patterns.

## Important APIs/Data Structures
- Option `remove-dead-args-and-results` configures cleanup behavior.
- `populateDecomposeLinalgOpsPattern` supplies the decomposition rewrites.
- `TestLinalgDecomposeOps` applies the pattern set greedily.

## Control Flow
The pass builds a rewrite pattern set with decomposition patterns configured from options and greedily applies it to the operation. It is a direct pattern test driver.

## Dependencies
- Affine IR, Linalg transform utilities, Pass support, and greedy rewrite driver.

## Integration Points
- Registered by `registerTestLinalgDecomposeOps()`.
- Built in the Linalg test pass library.

## Risks
- Dead argument/result cleanup affects expected IR shape.
- Greedy rewrite order can change decomposition sequencing.

## Test/Build Signals
Test signal is decomposed Linalg IR and optional removal of unused operands/results.
