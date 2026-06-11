# Research: sources/mold/third-party/zstd/lib/compress/zstdmt_compress.c

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstdmt_compress.c`
Implements zstd’s internal multithreaded compressor context, worker scheduling, buffer/context pools, and streaming job pipeline. The file owns the lifecycle of `ZSTDMT_CCtx`, worker job descriptors, shared serial state for checksum/LDM sequencing, and streaming flush behavior.

Important symbols/configuration:
- `ZSTDMT_bufferPool`, `ZSTDMT_seqPool`, `ZSTDMT_CCtxPool`: reusable pools for output buffers, raw sequence storage, and per-job `ZSTD_CCtx`.
- `SerialState`: serialized cross-job state for LDM sequence generation and frame checksum (`xxhState`), guarded by `mutex`/`cond` plus a separate `ldmWindowMutex`.
- `ZSTDMT_jobDescription`: per-job shared state between producer thread and worker thread, including `src`, `prefix`, `dstBuff`, `cSize`, `consumed`, and per-job sync primitives.
- `ZSTDMT_compressionJob()`: worker entry point. It disables nested MT/LDM in the per-job params, performs serialized sequence generation, initializes compression with prefix or CDict, compresses in subchunks, and publishes progress incrementally.
- `ZSTDMT_initCStream_internal()` / `ZSTDMT_compressStream_generic()`: top-level streaming init and producer/flush loop.
- Tuning macros: `BUF_POOL_MAX_NB_BUFFERS`, `SEQ_POOL_MAX_NB_BUFFERS`, `RSYNC_*`, `ZSTD_RESIZE_SEQPOOL` (currently disabled).
- Build gating: `ZSTDMT_createCCtx_advanced()` returns `NULL` unless `ZSTD_MULTITHREAD` is enabled.

Dependencies:
- Threading and pools from `../common/pool.h` and `../common/threading.h`.
- Compression internals from `zstd_compress_internal.h`, LDM from `zstd_ldm.h`, hashing/checksum/window helpers from shared internals.
- Uses `ZSTD_customMem` throughout, so allocator behavior is injected.

Integration role:
- This is the internal engine behind multithreaded `ZSTD_compress2` / `ZSTD_compressStream2`.
- It bridges public streaming input/output with a job queue, overlap/prefix management, optional rsyncable boundaries, and ordered output flushing.
- It also preserves frame semantics across jobs by serializing only the parts that must remain ordered.

Risks:
- Concurrency is subtle: many fields are intentionally shared with mixed locking discipline; comments document which fields require barriers and which rely on producer/worker ordering.
- `ZSTDMT_expandBufferPool()` / `ZSTDMT_expandCCtxPool()` free and recreate pools rather than growing in place, so resizing is only safe at init-time as intended.
- Correctness depends on ordered `nextJobID` progression and `ZSTDMT_serialState_ensureFinished()` skipping errored jobs; mistakes here would deadlock waiters.
- Overlap/window reuse logic in `roundBuff` is delicate, especially with LDM and prefix copying.
- Some conditionals use bitwise `&` / `|` on booleans deliberately; easy to misread during maintenance.

Study notes:
- Read in this order: pool types -> `SerialState` -> `ZSTDMT_compressionJob()` -> `ZSTDMT_initCStream_internal()` -> `ZSTDMT_compressStream_generic()`.
- Track the three counters carefully: `doneJobID`, `nextJobID`, `jobReady`.
- The design separates “serial preprocessing” (LDM/checksum state) from parallel block compression.
