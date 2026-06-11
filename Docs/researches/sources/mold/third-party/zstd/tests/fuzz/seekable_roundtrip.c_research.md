# Research: sources/mold/third-party/zstd/tests/fuzz/seekable_roundtrip.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/seekable_roundtrip.c`
- Purpose: fuzz round-trip behavior for the seekable format, then verify partial decompression from a random uncompressed offset.
- Important symbols:
  - Global `ZSTD_seekable_CStream *zscs` and `ZSTD_seekable *stream`.
  - `kSeekableOverheadSize = ZSTD_seekTableFooterSize` reserves room beyond ordinary `compressBound()`.
  - Randomized knobs: compression level, checksum flag, target offset and length.
- Dependencies: `zstd.h`, `zstd_seekable.h`, fuzz helpers/data producer.
- Integration role: specifically validates `zstd_seekable` encoder/decoder interaction and repeated `ZSTD_seekable_decompress()` calls needed to fulfill one logical seek read.
- Risks:
  - The decompression loop depends on forward progress (`dSize > 0`); infinite-loop avoidance is manual.
  - Buffering assumes the seekable footer overhead constant is sufficient for generated output.
- Study notes: the key semantic check is against `src + offset` for `uncompressedSize`, so this is not full-frame round-trip but randomized window extraction correctness.
