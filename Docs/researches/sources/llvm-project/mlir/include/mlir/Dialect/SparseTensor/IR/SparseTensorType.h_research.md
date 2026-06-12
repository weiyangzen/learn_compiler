# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorType.h

## Purpose
This header declares `SparseTensorType`, a C++ wrapper around `RankedTensorType` that makes sparse tensor dimension-vs-level distinctions explicit and provides a uniform query API for both encoded sparse tensors and unencoded dense tensors. It normalizes defaults so dense tensors behave like tensors with a default all-dense sparse encoding and so omitted default encoding fields are not observably different from explicit defaults.

## Important APIs and Data Structures
`SparseTensorType` stores a ranked tensor type, a sparse tensor encoding attribute, memoized level rank, and memoized dimension-to-level and level-to-dimension maps. It provides construction from `RankedTensorType` or from `ShapedType` plus encoding.

Factory-style methods create adjusted types while preserving shape and element type: `withEncoding`, `withDimToLvl`, `withoutDimToLvl`, `withBitWidths`, `withoutBitWidths`, `withExplicitVal`, `withImplicitVal`, and slice-related methods. Query methods cover encoding presence, all-dense/all-ordered state, permutation/identity maps, dimension and level ranks/shapes, batch level rank/shape, demapped type, dynamic dimension sizes, level types, coordinate/position widths and element types, explicit/implicit values, COO detection, COO type construction, and COO segment access.

The header also defines `getSparseTensorType(Value)` and `tryGetSparseTensorType(Value)` convenience helpers.

## Control Flow
Construction normalizes encoding-derived state once: if the encoding is identity, the stored affine maps are null maps and level rank equals dimension rank. Most methods then delegate to the encoding, but preserve bounds checks and default behavior for dense tensors. Shape translation is performed through the encoding for dim-to-level queries. Type-changing methods rebuild a `RankedTensorType` with the same shape and element type plus a modified encoding.

## Dependencies
The file includes `mlir/Dialect/SparseTensor/IR/SparseTensor.h`, which supplies generated dialect types, attributes, and level utilities. It depends on MLIR builtin tensor types, affine maps, values, attributes, and sparse tensor encoding APIs.

## Integration Points
This wrapper is the preferred type API throughout the sparsifier and sparse tensor codegen. It bridges high-level tensor types to storage layout, merger analysis, coordinate translation, pass rewrites, and operation verifiers. The implicit conversion operators ease migration for code that still expects `RankedTensorType`, `ShapedType`, or `Type`.

## Risks
Implicit conversion can create overload ambiguity, especially with APIs overloaded on `Type` and `TypeRange`; the header explicitly warns callers to use explicit casts or temporaries in those cases. Identity mappings require rank-aware comparison, so direct affine map equality is not always correct. Dense tensors are modeled through default sparse encoding behavior, so changes to encoding defaults can affect many callers.

## Test and Build Signals
Important signals are sparse tensor IR/unit tests that exercise default encodings, identity and non-identity maps, bitwidths, explicit and implicit values, dynamic shapes, COO segment detection, and dense tensor compatibility. Build failures usually surface through SparseTensor dialect libraries that include this wrapper heavily.
