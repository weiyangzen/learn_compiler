# Research: sources/llvm-project/mlir/lib/IR/AffineExpr.cpp

## Purpose
This file implements MLIR affine expression construction, uniquing, canonicalization, simplification, replacement, flattening, composition, and bound inference. It is the core implementation behind `AffineExpr`, `AffineBinaryOpExpr`, dimension/symbol expressions, and constant expressions.

## Important APIs/data structures
Public-facing functions and methods include `getAffineBinaryOpExpr`, `replaceDimsAndSymbols`, `replace`, `shiftDims`, `shiftSymbols`, `isSymbolicOrConstant`, `isPureAffine`, `getLargestKnownDivisor`, `isMultipleOf`, `isFunctionOfDim`, `isFunctionOfSymbol`, `getAffineDimExpr`, `getAffineSymbolExpr`, `getAffineConstantExpr`, arithmetic operators, `floorDiv`, `ceilDiv`, `%`, `compose`, `getAffineExprFromFlatForm`, `simplifyAffineExpr`, and `getBoundForAffineExpr`. `SimpleAffineExprFlattener` converts expression trees into flat coefficient vectors with local expressions for div/mod/semi-affine terms.

## Control Flow
Expression construction first attempts local simplification such as constant folding, operand ordering, zero/one identities, successive add/mul folding, modulo canonicalization, and div/mod simplification. If no simplification applies, storage is allocated through the context's affine `StorageUniquer`. Flattening walks expression trees postorder, pushes coefficient vectors for leaves, combines them for add/mul, and introduces locals for floor/ceil div, mod, and semi-affine operations. `simplifyAffineExpr` optionally performs semi-affine simplification, flattens the expression, reconstructs it, and returns the simplified tree.

## Dependencies
The file depends on `AffineExprDetail.h`, public affine expression/map APIs, affine expression visitors, integer sets, LLVM STL helpers, math helpers, and signed division/mod utilities. It uses `MLIRContext`'s affine storage uniquer for canonical storage identity.

## Integration Points
`AffineMap.cpp` builds and simplifies maps out of these expressions. Parser, printer, canonicalization, integer-set, affine dialect, and lowering code rely on the arithmetic and replacement behavior here. The flat-form conversion integrates with integer relation utilities that model affine constraints with local variables.

## Risks
Many simplifications are valid only under affine semantics such as positive divisors for modulo/division; undefined or poison cases are preserved or cause flattening failure. Overflow-aware constant folding sometimes returns no simplification, leaving larger expressions intact. Semi-affine local reconstruction is complex and sensitive to ordering assumptions. Any change to storage uniquing or operand canonicalization can affect pointer equality and downstream canonicalization.

## Test/build signals
Tests should cover arithmetic canonicalization, overflow non-folding, div/mod with positive and invalid divisors, symbolic division simplification, flat-form round trips, semi-affine product/div/mod locals, replacement and shifting of dims/symbols, composition through maps, largest-known-divisor queries, and bound inference with mixed-sign coefficients.
