# Research: sources/mold/third-party/zstd/contrib/pzstd/Pzstd.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Pzstd.cpp`
- Purpose: main pzstd execution pipeline, implementing parallel chunk compression, parallel frame decompression, ordered output writing, and file IO policy.
- Important symbols/deps: `pzstdMain()`, `handleOneInput()`, `asyncCompressChunks()`, `asyncDecompressFrames()`, `writeFile()`, plus buffer adapters `makeZstdInBuffer()` / `makeZstdOutBuffer()` / `advance()` / `split()`. Depends on `SharedState`, `SkippableFrame`, filesystem helpers, `ThreadPool`, `WorkQueue`, and zstd streaming APIs.
- Risks/study notes: compression splits input into independent frames sized as `1 << (windowLog + 2)`, trading ratio for parallelism; output ordering is preserved by queue-of-queues. Decompression falls back to serial behavior when the custom skippable prelude is absent, and overwrite prompting uses `getchar()`, so non-interactive use depends on verbosity and flags being set correctly.
