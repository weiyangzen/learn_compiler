# Research: sources/llvm-project/mlir/lib/Analysis/FlatLinearValueConstraints.cpp

## Purpose
This file bridges MLIR affine IR constructs and Presburger-style integer constraint systems. It flattens `AffineExpr`, `AffineMap`, and `IntegerSet` objects into coefficient rows, records local variables introduced for floor divisions and modulo operations, and extends `FlatLinearConstraints`/`FlatLinearValueConstraints` with MLIR `Value`-aware variable alignment, bounds, projection, and conversion back to affine forms.

## Important APIs/data structures
- `AffineExprFlattener` extends `SimpleAffineExprFlattener` and records constraints for local floor divisions in `localVarCst`.
- `SemiAffineExprFlattener` adds conservative constraints for supported semi-affine modulo expressions.
- `mlir::getFlattenedAffineExpr`, `mlir::getFlattenedAffineExprs`, and `mlir::getMultiAffineFunctionFromMap` expose flattening helpers for expressions, maps, sets, and Presburger multi-affine functions.
- `FlatLinearConstraints` methods implement map composition, affine bound insertion, slice bound extraction, local-variable reconstruction, integer-set conversion, and formatted printing.
- `FlatLinearValueConstraints` adds SSA `Value` identifiers to non-local variables and provides value-aware insertion, lookup, merging, symbol alignment, map alignment, projection, and bounding-box union.
- Helper routines such as `detectAsMod`, `detectAsFloorDiv`, `detectAsExpr`, and `computeUnknownVars` infer affine expressions for variables from constraints.

## Control Flow
Flattening starts in `getFlattenedAffineExprs`, builds a flattener, walks expressions post-order, collects flattened coefficient vectors, and copies local division constraints into the caller-provided constraint system. Map composition and bound insertion call `flattenAlignedMapAndMergeLocals`, which may insert new locals and append the local constraints before adding equality or inequality rows.

Slice and bound reconstruction first normalize constraints, then populate a memo table with known dimensions and symbols. The code iteratively detects constants, modulo values, floor divisions, or equality-derived expressions until no more variables can be resolved. `getSliceBounds`, `getLowerAndUpperBound`, and `getConstantBoundOnDimSize` then synthesize affine maps from the recovered expressions or from lower/upper constraint pairs.

Value-aware paths insert dimensions and symbols through `FlatLinearValueConstraints::insertVar`, attach `Value` identifiers, and use `mergeAndAlignVars`, `mergeSymbolVars`, and `mergeLocalVars` to align two systems before combining or comparing them.

## Dependencies
The file depends on `FlatLinearValueConstraints.h`, Presburger support (`PresburgerSpace`, `Simplex`, `Utils`), affine IR APIs (`AffineExprVisitor`, `Builders`, `IntegerSet`), MLIR support aliases, and LLVM containers/debug printing. It also relies on Presburger operations inherited from `IntegerPolyhedron` and `IntegerRelation`, especially variable insertion/removal, local floor-div representation, Fourier-Motzkin elimination, constraint appending, GCD normalization, and bounding-box union.

## Integration Points
This is the main adapter between MLIR affine analysis utilities and the lower-level Presburger library. Users that need dependence/slice bounds, affine map composition, integer-set emission, or SSA-value-aligned constraints interact with the APIs implemented here. `alignAffineMapWithValues` integrates affine maps with the current value ordering, while `getMultiAffineFunctionFromMap` feeds affine map semantics into Presburger multi-affine function machinery.

## Risks
- Local variables must remain ordered consistently with flattened rows; incorrect insertion or merging changes constraint meaning.
- Semi-affine support is intentionally partial and conservative. Unsupported forms fail flattening, while supported modulo constraints depend on positivity assumptions.
- Bound reconstruction can over-approximate when locals cannot be expressed explicitly, especially in slice-bound computation.
- Several methods assume values exist for aligned non-local variables and assert on mismatches; malformed callers may hit debug-only failures or silent skipped bounds.
- Integer overflow risk is reduced by Presburger integer types in lower layers, but this file also uses `int64_t` flattened coefficients for affine expressions.

## Test/build signals
This file should be compiled with the MLIR Analysis library that owns `FlatLinearValueConstraints.h` and links against Presburger analysis code. Useful tests are affine-map flattening with floor divisions/modulo, integer-set round trips through `getAsIntegerSet`, value alignment across systems with reordered dims/symbols, slice-bound extraction with locals, and failure behavior for unsupported semi-affine expressions. Debug output is guarded by `DEBUG_TYPE "flat-value-constraints"` and can help validate generated rows and slice bounds.
