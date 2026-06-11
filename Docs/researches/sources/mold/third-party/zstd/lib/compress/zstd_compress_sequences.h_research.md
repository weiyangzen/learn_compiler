# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.h`
- Purpose: public-to-`lib/compress` declaration surface for sequence entropy selection, FSE table building, and sequence bitstream encoding.
- Important symbols/configuration: `ZSTD_DefaultPolicy_e`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`.
- Dependencies: includes `zstd_compress_internal.h`, `../common/fse.h`, and `../common/zstd_internal.h`.
- Integration role: used by entropy-building code and superblock compression to share sequence-compression primitives without exposing implementation details globally.
- Risks: the API assumes callers pass coherent counts, symbol ranges, default norms, and workspace sizes; there are few safety rails at the declaration level.
- Study notes: treat this as the compact map of what sequence-compression services exist before reading the larger `.c` file.
