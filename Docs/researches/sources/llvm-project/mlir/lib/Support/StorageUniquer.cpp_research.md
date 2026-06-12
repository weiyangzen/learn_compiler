# Research: sources/llvm-project/mlir/lib/Support/StorageUniquer.cpp

## Purpose
Implements MLIR's generic storage uniquing service for singleton and parametric storage objects.

## Important APIs/data structures
`ParametricStorageUniquer` owns sharded `DenseSet`s of hashed storage objects and optional destructors. `StorageUniquerImpl` maps `TypeID`s to parametric uniquers or singleton instances and manages allocators. Public `StorageUniquer` methods register, query, create, mutate, and configure multithreading.

## Control Flow
Parametric lookup first checks a thread-local cache, then a shard under reader lock, then creates under writer lock. Mutations lock a deterministic shard when threading is enabled. Singleton registration constructs one storage instance in the main allocator.

## Dependencies
Depends on `StorageUniquer.h`, MLIR LLVM support aliases, thread-local cache, `TypeID`, and LLVM RW mutex support.

## Integration Points
Used throughout MLIR for uniqued attributes, types, affine constructs, and other context-owned storage.

## Risks
Thread-safety relies on correct `disableMultithreading` configuration and deterministic hashing/equality. Destructors are function references stored in uniquers, so lifetime assumptions of those callables matter.

## Test/build signals
Unit tests should cover singleton/parametric registration, duplicate creation, mutation, multithreaded lookup, and destruction paths.
