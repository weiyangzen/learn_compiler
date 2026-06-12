# Research: sources/llvm-project/mlir/lib/IR/AffineMapDetail.h

## Purpose

`AffineMapDetail.h` defines the private storage object behind MLIR `AffineMap` uniquing. It is an implementation-detail header for keeping an affine map's dimension count, symbol count, result expressions, and context in allocator-owned storage.

## Important APIs/data structures

- `mlir::detail::AffineMapStorage` derives from `StorageUniquer::BaseStorage` and `llvm::TrailingObjects<AffineMapStorage, AffineExpr>`.
- `KeyTy` is `std::tuple<unsigned, unsigned, ArrayRef<AffineExpr>>`, carrying dimension count, symbol count, and result expressions for uniquing.
- `numDims`, `numSymbols`, `numResults`, and `context` are the stored map metadata.
- `results()` returns the trailing `AffineExpr` array.
- `operator==` compares a storage object to a uniquing key.
- `construct(StorageUniquer::StorageAllocator &, const KeyTy &)` allocates enough trailing storage and copies the result expressions.

## Control Flow

Creation is driven by the storage uniquer: the caller provides a `KeyTy`, `construct` computes `totalSizeToAlloc<AffineExpr>`, allocator-allocates aligned memory, placement-news `AffineMapStorage`, copies the dimensions/symbols/result count, and uninitialized-copies the result expressions into trailing storage. Equality checks use the stored counts plus `results()` when the uniquer probes existing entries.

## Dependencies

This file depends on MLIR affine expression/map declarations and `StorageUniquer`; it also uses LLVM `ArrayRef` and `TrailingObjects`. It intentionally stores `AffineExpr` handles, not expression internals.

## Integration Points

`AffineMap` construction and lookup code uses this storage type through MLIR's storage uniquing layer. The `context` field is documented as caller-set, so code outside this header must associate the storage with the correct `MLIRContext` after construction.

## Risks

The trailing-object layout makes `numResults` and the allocation size inseparable; any mismatch would corrupt result access. `KeyTy` uses `ArrayRef`, so callers must ensure the referenced expressions remain valid during the uniquing call. The `context` is not initialized in `construct`, which is intentional but easy to misuse if construction paths change.

## Test/build signals

Build coverage comes from any target compiling MLIR IR affine map support. Runtime signals are affine map creation, equality/uniquing behavior, and printing/parsing round trips that rely on stable result expression storage.
