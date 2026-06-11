# Research: sources/mold/third-party/zstd/tests/bigdict.c

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/bigdict.c`
Purpose: stress test very large-window streaming compression/decompression with huge buffers. Key symbols/config: `compress()` round-trips streamed output immediately through `ZSTD_decompressStream()`, main sets many explicit `ZSTD_c_*` parameters and `ZSTD_d_windowLogMax`, then compresses 11 GiB worth of 1 GiB chunks from a 2 GiB buffer. Dependencies: `datagen.h`, `mem.h`, static-linking-only `zstd.h`. Integration: targeted regression/stability test for large dictionaries/windows. Risks/study notes: requires massive memory/address space and returns early on some failures without cleanup; good file to study for streamed `compressStream2`/`decompressStream` interplay.
