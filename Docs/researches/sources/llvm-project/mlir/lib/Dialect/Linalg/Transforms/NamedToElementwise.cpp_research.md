# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/NamedToElementwise.cpp

## Purpose
This file rewrites selected named Linalg elementwise operations, such as `linalg.add` and `linalg.exp`, into the category operation `linalg.elementwise`. The goal is to expose a common operation form for downstream elementwise-specific optimizations such as folding broadcast and transpose into indexing maps.

## Important APIs/data structures
The helper `getKind(Operation *)` maps each supported named op type to an `ElementwiseKind` enum. `NamedToElementwisePattern<NamedOpTy>` is the templated rewrite pattern. The exported API is `mlir::linalg::populateLinalgNamedToElementwisePatterns`.

The rewrite constructs an `ElementwiseKindAttr`, preserves the source op's indexing maps, and creates a `linalg::ElementwiseOp` with the same DPS inputs and inits.

## Control Flow
For each supported named op type, the population function registers a `NamedToElementwisePattern`. When matched, the pattern builds attributes `kind` and `indexing_maps`, then replaces the named op with a new `ElementwiseOp` carrying the original inputs and destinations.

Supported kinds include select, add, sub, mul, div, unsigned div, powf, exp, log, abs, ceil, floor, negf, reciprocal, round, sqrt, rsqrt, square, tanh, and erf.

## Dependencies
The file depends on Linalg IR, Linalg passes and transforms, pattern matching, greedy rewrite driver, LLVM small vectors, and LLVM `TypeSwitch`.

## Integration Points
This is used by the Linalg morphing pass and can be run before `FoldIntoElementwise.cpp` patterns. It provides the category-level representation that lets elementwise transforms handle many named ops uniformly.

## Risks
`getKind` uses `DefaultUnreachable`, so it must only be called for registered supported op types. The rewrite assumes the named op's indexing maps and DPS operands are directly valid for `ElementwiseOp`.

## Test/build signals
Tests should cover every registered named op kind, preserving inputs, outputs, maps, and result replacement. Negative coverage should ensure unsupported named ops are not matched because no pattern is registered for them.
