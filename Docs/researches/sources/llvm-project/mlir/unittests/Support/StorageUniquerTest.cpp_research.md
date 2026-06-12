# Research: sources/llvm-project/mlir/unittests/Support/StorageUniquerTest.cpp

## Purpose
`StorageUniquerTest.cpp` checks that `StorageUniquer` correctly destroys storage objects with non-trivial destructors.

## Important APIs and Data Structures
`StorageUniquer`, storage classes with `KeyTy`, `construct`, equality, allocator-backed construction, and GoogleMock assertions.

## Control Flow
The test defines simple and non-trivial storage classes, creates uniqued instances through `StorageUniquer`, and observes destructor side effects when the uniquer is destroyed.

## Dependencies
Depends on `mlir/Support/StorageUniquer.h` and GoogleMock.

## Integration Points
Storage uniquing underpins MLIR types, attributes, affine objects, and other immutable uniqued storage.

## Risks
Missing destructor calls leak resources for storage objects that own external state. Incorrect allocation or key handling can break uniquing guarantees.

## Test and Build Signals
`StorageUniquerTest.NonTrivialDestructor` passing confirms non-trivial storage cleanup occurs.
