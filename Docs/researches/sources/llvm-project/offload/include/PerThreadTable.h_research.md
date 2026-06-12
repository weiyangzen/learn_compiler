# Research: sources/llvm-project/offload/include/PerThreadTable.h

## Purpose
This header implements generic per-thread storage helpers for offload runtime objects and containers.

## Important APIs and Data Structures
It defines `PerThread<ObjectType>`, `ContainerConcepts<ContainerTy>`, `PerThreadTable<ContainerType, ObjectType>`, and `PerThreadContainer<ContainerType, ReserveSize>`. Storage uses `thread_local std::shared_ptr` entries and a global list protected by a mutex for cleanup/deinit traversal.

## Control Flow
Each thread lazily creates its own storage and registers it in `ThreadDataList`. Current-thread operations add, erase, size, and iterate local entries. `clear` and `deinit` iterate all registered thread entries and assert that no other thread is concurrently adding entries.

## Dependencies
It depends on LLVM `SmallVector` and `Error`, C++ smart pointers, mutexes, type traits, and container APIs such as `begin`, `end`, `clear`, `reserve`, and `resize`.

## Integration Points
`InteropTblTy` derives from `PerThreadTable` to track implicit interop objects. The generic helpers can also support other runtime per-thread maps or vectors.

## Risks
Destruction and global clearing assert that no thread is adding entries; incorrect runtime shutdown ordering can trip assertions. The container concept detection is template-heavy and assumes supported containers match the expected vector/map-like operations.

## Test and Build Signals
Threaded interop tests and runtime deinitialization tests exercise this code. Compile-time template instantiation by `InteropAPI.h` validates supported container patterns.
