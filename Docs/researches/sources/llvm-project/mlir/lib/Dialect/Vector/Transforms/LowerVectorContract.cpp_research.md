# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorContract.cpp

## Purpose
This file implements target-independent lowering for `vector.contract` and `vector.outerproduct`. It supports outer-product lowering, dot-style lowering, elementwise lowering for degenerate reductions, and recursive unrolling of parallel and reduction dimensions.

## Important APIs/data structures
- Helper functions adjust affine maps and iterator arrays when dimensions are removed: `adjustMap`, `adjustIter`, `getResultIndex`, and `getReductionIndex`.
- `reshapeLoad` and `reshapeStore` recursively extract or insert slices while lowering one dimension.
- `createContractArithOp`, `createAdd`, and `createMul` generate integer/floating arithmetic and reductions, including masked passthrough handling for FMA.
- `ContractionOpToOuterProductOpLowering`, `ContractionOpToDotLowering`, `ContractionOpLowering`, and `ContractOpToElementwise` are mask-aware contraction patterns.
- `UnrolledOuterProductGenerator` recognizes matmat, matvec, transposed matvec, and dot forms for outer-product generation.
- `OuterProductOpLowering` lowers `vector.outerproduct` to broadcast, arithmetic, extract, and insert operations.
- `populateVectorContractLoweringPatterns` and `populateVectorOuterProductLoweringPatterns` export patterns.

## Control Flow
`ContractionOpLowering` first validates element type compatibility and currently supports `ADD` contractions in the generic path. It tries specialized outer-product, dot, and elementwise patterns before falling back to recursive unrolling. Recursive lowering selects batch dimensions first, then free LHS/RHS dimensions, and finally reduction dimensions. Each recursive step constructs lower-rank affine maps/iterator attrs, emits lower-rank `vector.contract`, optionally wraps it with `maskOperation`, and inserts the result back.

## Dependencies
The file depends on Arith, MemRef, dialect indexing and structured op utilities, Vector IR, Vector lowering declarations, Vector utils, built-in types, locations, pattern matching, and type utilities.

## Integration Points
This is a central pattern provider for Vector transform ops and vector lowering pipelines. It consumes `MaskableOpInterface` and `MaskingOpInterface` so masked contractions and outer products can be lowered while preserving masks.

## Risks
Scalable dimension unrolling is rejected in several paths, leaving some contractions for other lowerings. The generic path only handles matching operand/accumulator element types and `ADD` kind. The current source contains a duplicated `if (!batchDimMap.empty())` line in `ContractionOpLowering::matchAndRewriteMaskableOp`, which is worth checking in build/format validation. IR size can grow quickly because the recursive strategies unroll fixed dimensions.

## Test/build signals
Tests should cover matmul-to-outerproduct, dot lowering, elementwise unit reduction lowering, masked and unmasked contractions, scalable-dimension failures, and outerproduct scalar/vector RHS cases. Build success depends on Vector interfaces and utility helpers.
