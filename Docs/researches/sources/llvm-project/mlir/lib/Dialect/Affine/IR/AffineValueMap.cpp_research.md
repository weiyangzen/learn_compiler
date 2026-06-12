# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/AffineValueMap.cpp

## Purpose
`AffineValueMap.cpp` implements `AffineValueMap`, a compact pairing of an `AffineMap` with its SSA operands and optional result values. It provides composition, canonicalization, difference, equality, and simple query helpers used by affine analyses and affine loop utilities.

## Important APIs/data structures
- Constructors and `reset` store an `AffineMap`, operand values, and result values.
- `composeSimplifyAndCanonicalize` fully composes producer affine applies, simplifies the map, and drops unused operands.
- `AffineValueMap::difference` builds a new value map representing elementwise `a - b` over matching result counts.
- `isMultipleOf` delegates to `AffineMap::isMultipleOf`.
- `isFunctionOf` checks whether a result expression depends on the operand position associated with a given `Value`.
- Accessors expose individual operands, all operands, and the underlying `AffineMap`.
- `operator==` compares two value maps by computing their difference and checking that every result is constant zero.

## Control Flow
Construction copies operand and result ranges into owned vectors. Composition pulls in defining `affine.apply` maps via `fullyComposeAffineMapAndOperands`, then runs one more canonicalization pass to remove unused operands. Difference splits both input maps into dim and symbol operands, concatenates dims first and symbols second, shifts the second map's dim/symbol positions, subtracts corresponding result expressions, fully composes the combined map, canonicalizes operands, simplifies the map, and resets the output value map.

`isFunctionOf` first finds the queried SSA value in the operand vector, then asks the selected affine expression whether it is a function of that dimension position. Equality is intentionally semantic for affine expressions after composition rather than a raw pointer/vector comparison.

## Dependencies
- Public header `mlir/Dialect/Affine/IR/AffineValueMap.h`.
- Affine utilities from `AffineOps.h`, especially `fullyComposeAffineMapAndOperands` and `canonicalizeMapAndOperands`.
- MLIR `AffineMap`, `AffineExpr`, and `Value` APIs.
- LLVM helpers such as `llvm::all_of`.

## Integration Points
- `AffineParallelOp` uses `AffineValueMap` to represent lower/upper bound maps and compute constant ranges through `AffineValueMap::difference`.
- Affine analyses can use equality and difference without manually aligning dimensions and symbols.
- Canonicalization here relies on the same dim-then-symbol operand invariant maintained by `AffineOps.cpp`.

## Risks
- `difference` asserts equal result counts; callers must validate shape compatibility before comparing unrelated maps.
- Operand alignment is positional. If a map and operand vector are out of sync, `isFunctionOf`, difference, and equality can return misleading answers.
- `isFunctionOf` is conservative and only checks dimension dependence after finding the value in operands; symbol-position dependence and composed forms may require prior canonicalization.
- Equality depends on simplification reducing equivalent expressions to zero differences; incomplete simplification can leave semantically equal maps unequal.

## Test/build signals
- Build signal is successful compilation as part of `MLIRAffineDialect`.
- Unit or dialect tests should cover difference between maps with overlapping dims/symbols, shifted second-map positions, duplicate operands, composed affine.apply operands, and equality after canonicalization.
- Regression tests should include maps with constants, unused operands, and multi-result maps to confirm operand pruning and zero-difference detection.
