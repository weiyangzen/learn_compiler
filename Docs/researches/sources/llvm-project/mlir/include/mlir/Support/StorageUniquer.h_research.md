# Research: sources/llvm-project/mlir/include/mlir/Support/StorageUniquer.h

## Purpose
This header declares MLIR's generic storage uniquing facility for immutable and optionally mutable storage classes, such as types and attributes.

## Important APIs/Data Structures
`StorageUniquer` owns an opaque implementation. `BaseStorage` is the required base for uniqued storage. `StorageAllocator` provides bump allocation and copy helpers. Registration APIs distinguish parametric and singleton storage types. `get` constructs or finds storage by `TypeID` and key, and `mutate` updates mutable components through a storage-provided method.

## Control Flow
A dialect registers storage classes with the uniquer. Callers request instances by type id and constructor arguments. The uniquer derives a key using `Storage::getKey` or `Storage::KeyTy`, hashes it through `Storage::hashKey` or `DenseMapInfo`, compares existing storage with the key, and constructs missing instances through `Storage::construct`.

## Dependencies
It depends on `LLVM.h`, `TypeID`, LLVM arrays, dense sets, strings, bump allocation, and hashing/detection idioms.

## Integration Points
This is foundational for uniqued MLIR types, attributes, affine objects, and other context-owned storage. Dialects use it indirectly through MLIR context facilities.

## Risks
Storage classes must implement the key, equality, construction, cleanup, and mutation contracts exactly. Mutable data allocated through the bump allocator can retain old states. Threading behavior depends on `disableMultithreading` and the implementation.

## Test/Build Signals
Tests should register singleton and parametric storage, verify pointer uniquing for equal keys, custom hash paths, cleanup/destructor behavior, mutation success and failure, and multithreaded access modes.
