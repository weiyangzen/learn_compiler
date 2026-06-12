# Research: sources/llvm-project/offload/plugins-nextgen/common/include/MemoryManager.h

## Purpose
`MemoryManager.h` implements a target-independent per-device memory pooling layer. It wraps a target-specific allocator, reuses freed device allocations by size bucket, and can release cached blocks when fresh allocation fails.

## Important APIs/Data Structures
- `DeviceAllocatorTy` is the abstract backend interface with `allocate(size_t, void *, TargetAllocTy)` and `free(void *, TargetAllocTy)`.
- `MemoryManagerTy` owns bucketed free lists and delegates actual allocation/free to a `DeviceAllocatorTy`.
- `BucketSize` defines buckets from 0 through 8192 bytes, with `SizeThreshold` defaulting to 8192 unless overridden.
- `NodeTy` records allocation size and target pointer.
- `FreeListTy` is a `std::multiset<std::reference_wrapper<NodeTy>, NodeCmpTy>` ordered by size.
- `PtrToNodeTable` maps target pointers to stable node records, while per-bucket mutexes and `MapTableLock` protect shared state.
- `getSizeThresholdFromEnv()` reads `LIBOMPTARGET_MEMORY_MANAGER_THRESHOLD` and reports whether the user explicitly disabled pooling.

## Control Flow
`allocate` returns `nullptr` immediately for zero-size requests. Requests above `SizeThreshold` bypass pooling and call the device allocator directly, with an OOM fallback that frees all cached blocks and retries. Smaller requests find a bucket using `floorToPowerOfTwo`, try to reuse a node from the matching free list, and allocate a new device block plus map entry if no cached node is available. `free` looks up the pointer; managed pointers are returned to the matching free list for reuse, while unknown pointers are forwarded directly to the backend allocator. The destructor walks all known nodes and returns their pointers to the backend.

## Dependencies
- A target-specific `DeviceAllocatorTy` implementation, such as the AMDGPU memory pool allocator.
- Shared debug output and utility/error helpers.
- LLVM `Error`/`Expected` plus standard containers and mutexes.
- `TargetAllocTy` from `omptarget.h`.

## Integration Points
- Target plugins instantiate one manager per device or memory-pool role and provide backend allocation through `DeviceAllocatorTy`.
- Generic plugin allocation paths can size the manager through `LIBOMPTARGET_MEMORY_MANAGER_THRESHOLD`.
- AMDGPU uses this common manager for kernel-argument and pinned staging buffers with a high threshold.

## Risks
- Bucket lookup only searches one bucket; it does not search larger buckets, so reusable larger blocks in nearby buckets are not used for smaller requests.
- Managed nodes stay in `PtrToNodeTable` until manager destruction or cache flush, so high churn across sizes can retain memory.
- `freeAndAllocate` releases all cached blocks under per-bucket locks, then erases map entries separately; correctness depends on no concurrent use of those cached nodes.
- Backend `allocate` returning `nullptr` is treated as OOM, but backend errors and null returns have distinct handling expectations.
- The destructor logs backend free failures but cannot return them.

## Test/Build Signals
- Build is header-only apart from target allocator implementations and requires LLVM support headers.
- Unit tests should cover zero allocation, threshold bypass, bucket reuse, unknown pointer free, OOM cache flush and retry, env threshold parsing, and explicit disable via `LIBOMPTARGET_MEMORY_MANAGER_THRESHOLD=0`.
- Threaded tests should stress concurrent allocate/free around bucket and map locks.
