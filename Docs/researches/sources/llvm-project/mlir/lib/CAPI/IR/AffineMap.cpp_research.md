# Research: sources/llvm-project/mlir/lib/CAPI/IR/AffineMap.cpp

## Purpose
This file exposes MLIR affine map construction, printing, classification, result access, submap extraction, replacement, and unused-symbol compression through the C API.

## Important APIs/data structures
Important functions include `mlirAffineMapGetContext`, `mlirAffineMapEqual`, `mlirAffineMapPrint`, `mlirAffineMapDump`, `mlirAffineMapEmptyGet`, `mlirAffineMapZeroResultGet`, `mlirAffineMapGet`, `mlirAffineMapConstantGet`, `mlirAffineMapMultiDimIdentityGet`, `mlirAffineMapMinorIdentityGet`, `mlirAffineMapPermutationGet`, `mlirAffineMapIsIdentity`, `mlirAffineMapIsMinorIdentity`, `mlirAffineMapIsEmpty`, `mlirAffineMapIsSingleConstant`, `mlirAffineMapGetNumDims`, `mlirAffineMapGetNumSymbols`, `mlirAffineMapGetNumResults`, `mlirAffineMapGetResult`, `mlirAffineMapGetNumInputs`, `mlirAffineMapIsProjectedPermutation`, `mlirAffineMapIsPermutation`, `mlirAffineMapGetSubMap`, `mlirAffineMapGetMajorSubMap`, `mlirAffineMapGetMinorSubMap`, `mlirAffineMapReplace`, `mlirAffineMapCompressUnusedSymbols`. Data structures include `AffineMap`, `AffineExpr`, `MlirAffineMap`, `MlirAffineExpr`, `SmallVector`, callback printers, and a caller-provided population callback for `compressUnusedSymbols` results.

## Control Flow
Constructors unwrap contexts and expression arrays into `SmallVector`s, then call the corresponding `AffineMap` factory. Query functions directly forward to `AffineMap` methods. Submap construction copies C integer positions into unsigned vectors. `mlirAffineMapCompressUnusedSymbols` unwraps an array of maps, calls `compressUnusedSymbols`, then invokes the caller callback for each resulting map.

## Dependencies
Depends on public C affine map/IR headers, CAPI affine expression/map wrappers, CAPI utilities, and `mlir/IR/AffineMap.h`.

## Integration Points
This is core C API infrastructure for dialects and bindings that need affine indexing maps. SparseTensor and Linalg C APIs in this work item also pass or return `MlirAffineMap` values.

## Risks
Risks include array length mismatches, invalid result positions, unchecked assumptions around single-constant maps, and callback misuse in compression. The file notes a TODO for mutable affine map and additional AffineExpr-related C API coverage.

## Test/build signals
Tests should construct empty/zero-result/constant/identity/minor-identity/permutation maps, query all counters/properties, extract submaps, replace expressions, and validate compression callback order/results.

