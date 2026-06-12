# Research: sources/llvm-project/mlir/include/mlir/IR/AffineMap.h

## Purpose

`AffineMap.h` declares MLIR's immutable, uniqued multidimensional affine map value type. Affine maps map dimension and symbol identifiers to one or more affine expression results and are core to indexing, layout, permutation, projection, and affine analysis.

## Important APIs/Data Structures

- `AffineMap` wraps `detail::AffineMapStorage` and exposes constructors for empty, constant, identity, minor identity, filtered identity, permutation, target maps, and inferred maps.
- Query APIs cover context, dimensions, symbols, inputs, results, identity/minor identity/broadcast/permutation/projected permutation checks, constants, result positions, and function-of-dim/symbol checks.
- Transformation APIs include result dropping/insertion, replacement, dim/symbol shifting, constant folding, partial constant folding, composition, zero-result dropping, submaps, slices, and divisor queries.
- Free utilities include `simplifyAffineMap`, dim/symbol compression, attribute folding, duplicate removal, inverse permutation helpers, concatenation, projection, unused-bitvector calculation, and rank expansion.
- `MutableAffineMap` stores mutable result expressions and dimension/symbol counts before re-uniquing as an `AffineMap`.

## Control Flow

Clients build maps through static factories, which infer or accept dimension/symbol counts and result expressions. Most transformations construct new result expression vectors and return a newly uniqued map in the same context. Composition substitutes producer map results into consumer map dimension expressions while carrying symbols from both maps in the documented order.

Projection, compression, and inverse helpers analyze result expressions for dimension identifiers, constants, and permutation structure. `applyPermutationMap` uses a projected permutation map to index into an arbitrary source vector, treating constant-zero results as broadcast positions.

## Dependencies

The header depends on `AffineExpr`, `Value`, `Attribute`, `Builder`, `OpFoldResult`, `MLIRContext`, LLVM arrays, bitvectors, DenseMap hashing, and small-vector helpers.

## Integration Points

Affine maps are used throughout MLIR for memory indexing, layout maps, linalg/vector permutations, affine dialect operations, folding, canonicalization, and C API opaque pointer interop. The helpers here are common utilities shared by dialects that reason about projected permutations and broadcasts.

## Risks

Many helpers assume structural preconditions, such as symbol-less maps for permutation inversion or projected permutation maps for `applyPermutationMap`. Null maps and empty maps are distinct in several APIs. Composition requires result/dimension compatibility, and folding must track poison through optional output pointers.

## Test/Build Signals

Signals include affine parser/printer tests, identity/permutation/broadcast classification tests, composition and replacement tests, constant folding with poison propagation, projection/compression tests, inverse permutation examples, and DenseMap hashing of map handles.
