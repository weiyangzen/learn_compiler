# Research: sources/mold/third-party/zstd/contrib/seekable_format/examples/parallel_compression.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/parallel_compression.c`
- Purpose: demo showing how to compress file chunks independently in parallel and then assemble a seekable archive with an explicit seek table.
- Important symbols/deps: uses zstd thread pool `POOL_*`, per-job `compressFrame()`, `XXH64` checksums, `ZSTD_seekable_createFrameLog()`, `ZSTD_seekable_logFrame()`, and `ZSTD_seekable_writeSeekTable()`.
- Risks/study notes: synchronization is a busy-wait on `job.done` with sleeps, so it is simple but inefficient. Frame sizes are limited to what fits in 32-bit compressed-size fields.
