# Research: sources/mold/third-party/zstd/examples/streaming_compression_thread_pool.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/streaming_compression_thread_pool.c`
- Purpose/role: extends the streaming example to compress many files concurrently with `pthread`s, optionally sharing a zstd internal `ZSTD_threadPool` when `ZSTD_STATIC_LINKING_ONLY` exposes `ZSTD_CCtx_refThreadPool()`. `compress_args_t` carries per-job file/level data and optional shared pool pointer.
- Risks/study notes: each job still hardcodes `nbThreads = 16`, so external `POOL_SIZE` only controls shared pool size, not per-frame worker parameter. Error handling around `pthread_create()` is absent, and ownership is manual (`outName` freed inside worker), so this is illustrative concurrency code, not hardened production code.
