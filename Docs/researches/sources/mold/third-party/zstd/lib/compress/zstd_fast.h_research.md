# Research: sources/mold/third-party/zstd/lib/compress/zstd_fast.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_fast.h`
- Purpose: declares the fast matchfinder table-fill and block-compression entry points.
- Important symbols/configuration: `ZSTD_fillHashTable()`, `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, and `ZSTD_compressBlock_fast_extDict()`.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: small strategy-specific interface used by the compressor’s block-compressor selection logic.
- Risks: none in the header itself; correctness concerns live in the implementation and in how callers choose the right dict mode.
- Study notes: use this as the quick index for the fast-path implementation family.
