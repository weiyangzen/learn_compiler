# Research: sources/llvm-project/mlir/examples/toy/Ch3/include/toy/Ops.td

## Purpose
Defines the Ch3 Toy dialect operations, extending the Ch2 operation set with canonicalization-friendly traits and hooks for the high-level optimizer.

## Important APIs/Data Structures
- Defines the same main operations as Ch2: constants, arithmetic, functions, generic calls, print, reshape, return, and transpose.
- Marks `AddOp`, `MulOp`, `ReshapeOp`, and `TransposeOp` as `Pure`.
- Sets `hasCanonicalizer = 1` on `ReshapeOp` and `TransposeOp` so C++ can register canonicalization patterns.
- Keeps custom assembly, builders, verifiers, and `FunctionOpInterface`/terminator traits from Ch2.

## Control Flow
TableGen emits operation classes with canonicalizer hooks. At runtime, MLIR's canonicalizer pass calls `getCanonicalizationPatterns` implementations in `ToyCombine.cpp` for reshape and transpose operations.

## Dependencies
Includes MLIR function, symbol, and side-effect interface TableGen definitions and is built by `ToyCh3OpsIncGen`. It also indirectly coordinates with `mlir/ToyCombine.td` and `ToyCombine.cpp`.

## Integration Points
Generated declarations are included by `toy/Dialect.h` and consumed by dialect, MLIR generation, and optimization sources. The Ch3 driver can run canonicalization with `-opt`, relying on these operation definitions.

## Risks
Canonicalizer declarations must stay synchronized with handwritten definitions. Marking operations `Pure` permits dead-code and canonicalization reasoning, so side-effect modeling must remain accurate. Rewrite patterns assume reshape/transpose semantics declared here.

## Test/Build Signals
Build signal is `ToyCh3OpsIncGen` plus successful compilation of `ToyCombine.cpp`. Runtime signal is `toyc-ch3 -emit=mlir -opt` folding redundant reshapes, constant reshapes, and double transposes.
