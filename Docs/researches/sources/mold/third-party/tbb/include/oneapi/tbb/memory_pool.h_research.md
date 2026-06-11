# Research: sources/mold/third-party/tbb/include/oneapi/tbb/memory_pool.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/memory_pool.h`

Purpose: preview memory-pool API built on top of oneTBB scalable allocator/RML memory pool primitives.

Important symbols/configuration:
- Entire header requires `TBB_PREVIEW_MEMORY_POOL`; otherwise preprocessing fails.
- `pool_base`: noncopyable base exposing `recycle()`, `malloc()`, `free()`, `realloc()`, and protected `destroy()`.
- `memory_pool_allocator<T, P>`: STL-style allocator adapter bound to a `pool_base`-like object.
- `memory_pool<Alloc>`: thread-safe variable-size pool using an underlying allocator `Alloc`.
- `fixed_pool`: pool backed by a single user-supplied buffer.

Dependencies/integration:
- Depends on `scalable_allocator.h` and `rml::pool_*` APIs (`pool_create_v1`, `pool_malloc`, `pool_realloc`, `pool_destroy`, etc.).
- Exception paths use `throw_exception` with `std::bad_alloc`, `std::runtime_error`, `std::invalid_argument`.
- `memory_pool_allocator` is compatible with standard allocator-based containers.

Risks:
- Preview-only API suggests instability.
- `fixed_pool` is one-shot: `allocate_request` zeroes `my_size` after first use and asserts the buffer is not reused.
- `memory_pool` callback bridge assumes allocator units are `sizeof(Alloc::value_type)` and that raw byte counts remain aligned to that unit.
- Exception-disabled behavior is only partially addressed; comments acknowledge limited support.

Study notes:
- This header is mostly self-contained and useful for understanding allocator integration boundaries.
- `memory_pool_allocator<void, P>` exists for allocator completeness and rebind support.
- Destruction order matters: `memory_pool::~memory_pool()` destroys the pool before `my_alloc` is torn down.
