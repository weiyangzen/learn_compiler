# Research: sources/mold/third-party/zstd/lib/common/pool.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/pool.h`
- Purpose/role: public internal interface for the thread pool abstraction used by multithreaded zstd components. It declares opaque `POOL_ctx`, allocator-aware creation, queueing, resizing, and memory-size inspection functions plus the `POOL_function` callback type.
- Risks/study notes: ownership/lifetime of `opaque` is entirely the caller’s responsibility because jobs may run asynchronously. Queue size is fixed after creation; only thread count can change.
