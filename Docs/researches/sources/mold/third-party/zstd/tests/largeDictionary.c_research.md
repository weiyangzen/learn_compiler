# Research: sources/mold/third-party/zstd/tests/largeDictionary.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/largeDictionary.c`
- Purpose: stress test streaming compression/decompression with very large window settings and huge total input volume.
- Important symbols/configuration: `compress()` wraps `ZSTD_compressStream2` plus immediate round-trip via `ZSTD_decompressStream`; main configures `windowLog=31`, multithreaded compression params, checksum, `btopt`, and compresses 11 GiB worth of 1 GiB chunks from a 2 GiB generated buffer.
- Dependencies/integration: uses `datagen.h`, `mem.h`, `ZSTD_STATIC_LINKING_ONLY`, `zstd.h`; exercises advanced/internal parameter ranges.
- Risks/study notes: memory footprint is enormous (`bufferSize = 1<<31`, `roundtrip = 1<<30`, plus `compressBound` output), so this is resource-heavy and likely intended for large-machine stress testing, not routine CI.
