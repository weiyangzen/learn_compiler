# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.h`
- Purpose: declares the literal-compression entry points and documents preconditions for callers.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, and `ZSTD_compressLiterals()`, including workspace-alignment and minimum-size expectations.
- Dependencies: includes `zstd_compress_internal.h` for `ZSTD_hufCTables_t` and `ZSTD_minGain()`.
- Integration role: thin API boundary used by other compression units, especially the block and superblock encoders.
- Risks: callers must provide correctly aligned and sufficiently large entropy workspace; misuse here would surface as compression failures or invalid output.
- Study notes: this header is useful as the minimal call contract once the larger internal header feels too broad.
