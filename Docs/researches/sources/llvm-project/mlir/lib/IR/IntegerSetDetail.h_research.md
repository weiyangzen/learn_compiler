# Research: sources/llvm-project/mlir/lib/IR/IntegerSetDetail.h

## Purpose

`IntegerSetDetail.h` defines the private storage class for MLIR `IntegerSet`. It is an implementation detail used by the integer set uniquing machinery to store arity, affine constraints, and equality flags in context-owned storage.

## Important APIs/data structures

- `detail::IntegerSetStorage` derives from `StorageUniquer::BaseStorage`.
- `KeyTy` is `std::tuple<unsigned, unsigned, ArrayRef<AffineExpr>, ArrayRef<bool>>`, representing dimension count, symbol count, constraints, and equality flags.
- `dimCount` and `symbolCount` store input arity.
- `constraints` stores affine expressions, each interpreted as `expr == 0` or `expr >= 0`.
- `eqFlags` stores one boolean per constraint to distinguish equality from inequality.
- `operator==` compares storage against a uniquing key.
- `construct()` allocates storage and copies array components into the `StorageUniquer` allocator.

## Control Flow

Integer set creation passes a key to the storage uniquer. The uniquer uses `operator==` to find existing storage with the same arity, constraints, and flags. If no match exists, `construct()` allocates a new `IntegerSetStorage`, copies scalar counts directly, and copies the constraint and flag arrays into allocator-owned memory before returning the storage pointer.

## Dependencies

The header depends on affine expressions, MLIR `StorageUniquer`, and LLVM `ArrayRef`. It is included by `IntegerSet.cpp` and likely by integer set construction code outside this work item through private implementation paths.

## Integration Points

This storage type backs all `IntegerSet` value objects. Public integer set accessors in `IntegerSet.cpp` read directly from these fields. Affine parser/printer and affine analysis code rely on the uniquing behavior to make integer set values cheap to copy and compare.

## Risks

The constraints and equality flags arrays must always have matching lengths; the storage class does not enforce this itself. Hashing behavior is inherited from the storage uniquer key path, so equality must stay consistent with the key type. Because arrays are copied into allocator storage, callers must pass complete, stable values at construction time. Any layout change must remain compatible with all public accessors that read these fields.

## Test/build signals

The main build signal is successful compilation of integer set construction and query code. Tests should create identical and distinct integer sets to verify uniquing, compare sets with changed equality flags, and exercise constraints with shared and different affine expressions. Public tests for `IntegerSet.cpp` indirectly validate this storage class.
