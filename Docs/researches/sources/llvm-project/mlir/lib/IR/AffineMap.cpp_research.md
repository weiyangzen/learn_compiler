# Research: sources/llvm-project/mlir/lib/IR/AffineMap.cpp

## Purpose
This file implements MLIR affine map creation, inspection, folding, replacement, composition, projection, compression, inversion, concatenation, simplification, and mutable-map support. It is the main implementation for maps from dimensions/symbols to affine expression results.

## Important APIs/data structures
Key APIs include constant and identity map builders, permutation/projected-permutation queries, broadcast helpers, `inferFromExprList`, map accessors, `constantFold`, `partialConstantFold`, expression walking, `replaceDimsAndSymbols`, `replace`, `dropResults`, `compose`, `dropZeroResults`, submap/slice helpers, `compressUnusedDims`, `compressUnusedSymbols`, `foldAttributesIntoMap`, `simplifyAffineMap`, `removeDuplicateExprs`, `inversePermutation`, `inverseAndBroadcastProjectedPermutation`, `concatAffineMaps`, `projectDims`, `projectSymbols`, `getProjectedMap`, unused-bitvector helpers, `expandDimsToRank`, and `MutableAffineMap`. The local `AffineExprConstantFolder` evaluates result expressions using constant operands.

## Control Flow
Builders create result expression arrays and call `AffineMap::get` with inferred or explicit input counts. Folding walks each result expression, resolves dim/symbol constants from operand attributes, computes arithmetic when all operands fold, and records poison for invalid div/mod. Composition rewrites the callee map's symbols, substitutes map results into dimensions, and returns a new map with concatenated symbols. Projection and compression build replacement vectors that either zero projected inputs or renumber retained inputs.

## Dependencies
The file depends on `AffineMapDetail.h`, affine expression APIs, builders, builtin attributes/types, LLVM bit vectors, small vectors, STL extras, and signed math helpers. It relies heavily on expression-level methods from `AffineExpr.cpp`, including replacement, shifting, simplification, and function-of-dim/symbol queries.

## Integration Points
Affine maps are used throughout MLIR indexing, layout, loop bounds, memory layout, vectorization, and canonicalization. `foldAttributesIntoMap` connects map manipulation to `OpFoldResult` values and attributes. `MutableAffineMap` supports transformations that edit result expressions before re-materializing an immutable affine map.

## Risks
Several APIs assume compatible numbers of dims/symbols across maps and assert on mismatch. `isSymbolIdentity` checks for `AffineDimExpr` positions despite the name, so callers must rely on tested behavior rather than the name alone. Composition and concatenation must carefully shift symbols to avoid collisions. Constant folding uses `int64_t`, not arbitrary-width APInt, which can miss or mishandle wider integer semantics.

## Test/build signals
Tests should cover identity/minor identity, broadcasting permutations, projected permutations with zeros, constant/partial folding including poison div/mod, replacement and composition with symbols, map compression across lists, projection with and without compression, inverse permutation behavior, attribute folding, simplification, duplicate removal, and mutable-map round trips.
