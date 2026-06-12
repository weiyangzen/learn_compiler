# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SparseTensor/MapRef.cpp

## Purpose
This file implements `MapRef`, a lightweight runtime view over sparse tensor dimension-to-level and level-to-dimension mappings. It classifies permutation maps and decodes compactly encoded floor, mod, and multiply expressions used by sparse tensor level mappings.

## Important APIs/data structures
The central type is `mlir::sparse_tensor::MapRef`, constructed from dimension rank, level rank, `dim2lvl`, and `lvl2dim` arrays. Methods include `isPermutationMap`, `isFloor`, `isMod`, and `isMul`. The implementation uses encoding helpers from sparse tensor enum infrastructure such as `isEncodedFloor`, `decodeIndex`, `decodeConst`, `isEncodedMod`, `isEncodedMul`, `decodeMulc`, and `decodeMuli`.

## Control Flow
Construction records raw array pointers and computes `isPermutation`. If the map is a permutation, it asserts that `lvl2dim[dim2lvl[l]] == l` for every level. `isPermutationMap` requires equal rank, no out-of-range mapped dimensions, and no duplicate targets. The decoding helpers check an encoded entry and, when matched, write decoded operands through reference parameters.

## Dependencies
The file depends on `mlir/ExecutionEngine/SparseTensor/MapRef.h` and `mlir/Dialect/SparseTensor/IR/Enums.h`. It also uses `std::vector<bool>` for duplicate detection.

## Integration Points
`Storage.cpp` constructs `MapRef` as part of `SparseTensorStorageBase`, making it available to storage algorithms that need to translate between dimension and level coordinates. Runtime creation in `SparseTensorRuntime.cpp` passes MLIR-generated mapping buffers that ultimately feed this view.

## Risks
`MapRef` stores borrowed pointers, so the caller-owned mapping arrays must outlive the object. Assertions validate permutation inverse consistency only in assert-enabled builds. Incorrect encoded mapping values can silently return false from the specialized queries and later affect coordinate translation.

## Test/build signals
Tests should exercise identity and non-identity permutations, duplicate/out-of-range maps, non-square maps, encoded floor/mod/mul entries, and inverse consistency. Build signals depend on the encoding helpers in sparse tensor enums retaining the expected names and semantics.
