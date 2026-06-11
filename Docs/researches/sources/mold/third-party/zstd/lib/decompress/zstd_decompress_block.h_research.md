# Research: sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.h

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.h`
- Purpose: internal header for compressed-block decompression. It exposes the block decoder and FSE-table builder to the rest of the decompressor while keeping these APIs out of the public surface.
- Important symbols: `streaming_operation` tells block code whether output/literal placement must respect streaming constraints; `ZSTD_decompressBlock_internal()` is the core internal block decoder; `ZSTD_buildFSETable()` exposes table construction; `ZSTD_decompressBlock_deprecated()` preserves an internal name that avoids deprecated-public-API warnings.
- Dependencies/integration: includes public `zstd.h`, internal `zstd_internal.h`, and `zstd_decompress_internal.h`; it is the bridge between frame-level logic in `zstd_decompress.c` and block-level implementation in `zstd_decompress_block.c`.
- Risks: comments explicitly state `ZSTD_buildFSETable()` cannot validate inputs and must only be called with prevalidated parameters and properly aligned workspace. This header is small, but it codifies invariants relied on by optimized implementation code.
- Study notes: useful as the minimal API map for decompression internals; if tracing call relationships, start here and then read the corresponding implementations.
