# Research: sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.c`
- Purpose: core compatibility layer that intercepts zlib APIs and optionally reroutes them to zstd compression/decompression while preserving the zlib surface.
- Key symbols/deps: global toggles `g_ZWRAP_useZSTDcompression` and `g_ZWRAPdecompressionType`; context types `ZWRAP_CCtx`/`ZWRAP_DCtx`; exported wrappers for `deflate*`, `inflate*`, `compress*`, `uncompress`, checksum passthroughs, and helper resets like `ZWRAP_deflateReset_keepDict`.
- Integration/risk/study: integration hinges on `Z_PREFIX` symbol remapping and on storing wrapper state inside `z_stream.state`/`reserved`; notable risks are process-global non-thread-safe mode switches, partial zlib feature coverage with explicit “not supported” failures, and subtle header-sniffing logic that swaps between native zlib and zstd mid-stream.
