# Research: sources/mold/third-party/zstd/lib/compress/zstd_fast.c

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_fast.c`
- Purpose: implements the “fast” matchfinder/block compressor family for no-dictionary, attached-dictionary (`dictMatchState`), and ext-dict modes, plus single-hash-table filling.
- Important symbols/configuration: `ZSTD_fillHashTable*()`, `ZSTD_match4Found_cmov()` / `_branch()`, `ZSTD_compressBlock_fast_*` generics and wrappers, and macro-generated specializations by `minMatch`. The no-dict path explicitly pipelines hash/table/load/compare work across adjacent positions.
- Dependencies: uses `zstd_compress_internal.h` for hashing, counting, repcode/offbase handling, window helpers, and sequence emission; dict paths additionally rely on short-cache tagged CDict tables from the internal header.
- Integration role: this is the main low-latency block compressor for `ZSTD_fast`-style strategies. It produces sequences directly into `SeqStore_t`, feeding later literals/sequences entropy coding.
- Risks: performance tricks drive structure here: pipelining, conditional moves, saved-invalid rep offsets, and ext-dict index rebasing. Those same tricks make edge cases easy to break, especially around repcode restoration, prefix/dict boundaries, and skipped tail positions.
- Study notes: the long comment above `ZSTD_compressBlock_fast_noDict_generic()` is the best guide to the intended microarchitecture. Read the no-dict path first, then compare how dict/ext-dict variants adapt match lookup and repcode checks.
