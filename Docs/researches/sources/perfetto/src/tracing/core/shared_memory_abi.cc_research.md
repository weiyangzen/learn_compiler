# Research: sources/perfetto/src/tracing/core/shared_memory_abi.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/shared_memory_abi.cc`
- Purpose: core implementation of Perfetto’s shared-memory buffer ABI: page partitioning, chunk state transitions, header layout, and concurrency-safe acquire/release logic.
- Important symbols: retry logic `kRetryAttempts`; helpers `WaitBeforeNextAttempt`, `InitChunkSizes`, `ClearChunkHeader`; `SharedMemoryABI::{Initialize,TryPartitionPage,TryAcquireChunk,GetFreeChunks,ReleaseChunk,GetPageAndChunkIndex}`; nested `Chunk` move semantics.
- Dependencies: atomics, platform build config, timing/sleep helpers, public `shared_memory_abi.h`.
- Integration role: fundamental ABI contract between trace writers/producers and tracing service readers for chunk ownership and packet accounting.
- Risks: heavy reliance on exact atomic/object layout and static assertions; some invalid states still use `PERFETTO_CHECK/DFATAL` instead of graceful error handling; contention fallback after repeated CAS failure leaves page potentially stuck.
- Study notes: two modes exist, default and shmem emulation, with different legal chunk-state transitions. Freeing the last chunk in a page de-partitions the page by resetting header bitmap to zero.
