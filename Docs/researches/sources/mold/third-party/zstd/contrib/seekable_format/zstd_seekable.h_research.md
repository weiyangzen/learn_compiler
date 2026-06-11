# Research: sources/mold/third-party/zstd/contrib/seekable_format/zstd_seekable.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/zstd_seekable.h`
- Purpose: public API and format contract for seekable zstd archives, including high-level streaming, raw seek-table construction, decompression, and direct seek-table access.
- Important symbols/deps: declares `ZSTD_seekable_CStream`, `ZSTD_seekable`, `ZSTD_seekTable`, constants for footer size/magic/max frames/max frame size, compression/decompression entrypoints, and advanced callback-based IO.
- Risks/study notes: several limits are ABI-significant, especially `ZSTD_SEEKABLE_MAXFRAMES` and `ZSTD_SEEKABLE_MAX_FRAME_DECOMPRESSED_SIZE`. The header documents that decompression may retain state across adjacent reads for efficiency, which is important for callers issuing many nearby range requests.
