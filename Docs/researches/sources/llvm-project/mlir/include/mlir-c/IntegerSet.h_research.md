# Research: sources/llvm-project/mlir/include/mlir-c/IntegerSet.h

## Purpose
This header declares the C API for MLIR integer sets, affine constraint collections used by affine dialect and analysis clients.

## Important APIs/Data Structures
- `MlirIntegerSet` is an opaque, context-owned integer set handle.
- Construction APIs include canonical empty sets, explicit constraint lists, and replacement-based derived sets.
- Query APIs return dimension, symbol, input, constraint, equality, and inequality counts.
- Constraint accessors return affine expressions and equality flags.

## Control Flow
Clients create or retrieve integer sets in a context, print or dump them, compare handles, derive replacement sets, and inspect constraints by index.

## Dependencies
It depends on `mlir-c/AffineExpr.h`, which provides affine expression handles and pulls in the needed C API support.

## Integration Points
Integer sets integrate with affine maps/expressions, affine operations, parsing/printing paths, and foreign-language bindings that need to construct affine constraints.

## Risks
`mlirIntegerSetEqual` is a shallow uniquing-based comparison and is not full semantic equivalence. Constraint and flag arrays must have at least the declared lengths. Replacement arrays must cover all original dimensions and symbols.

## Test/Build Signals
Tests should cover empty set creation, explicit constraints, replacement, equality limitations, canonical-empty detection, and round-trip printing.
