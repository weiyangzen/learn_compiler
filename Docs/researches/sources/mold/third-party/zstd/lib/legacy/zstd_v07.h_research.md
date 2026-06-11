# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v07.h

Source group: `group-007446-d637ecc465ea`
Grouped report: `Docs/researches/groups/group-007446-d637ecc465ea_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v07.h`
- Purpose: public ABI header for legacy zstd v0.7 decompression and streaming-decompression support.
- Important symbols/configuration: exported entry points include `ZSTDv07_decompress()`, `ZSTDv07_decompressDCtx()`, dictionary APIs (`ZSTDv07_decompress_usingDict()`, `ZSTDv07_createDDict()`, `ZSTDv07_decompress_usingDDict()`), frame introspection (`ZSTDv07_getDecompressedSize()`, `ZSTDv07_getFrameParams()`, `ZSTDv07_findFrameSizeInfoLegacy()`), and buffered APIs under `ZBUFFv07_*`. Opaque types are `ZSTDv07_DCtx`, `ZSTDv07_DDict`, and `ZBUFFv07_DCtx`.
- Dependencies: only `<stddef.h>` directly, plus Windows export decoration through `ZSTDLIBv07_API` when `ZSTDv07_DLL_EXPORT==1`.
- Integration role: stable include surface for consumers that still need to decode v0.7 frames without depending on the current zstd API. It separates ABI from the much larger implementation in `zstd_v07.c`.
- Risks: the API documentation repeatedly stresses exact compressed sizes and sufficient destination capacity; misuse will fail hard rather than degrade. The exported API is decompression-only here, so callers must not expect legacy compression support from this header subset.
- Study notes: `ZSTDv07_frameParams` exposes only the decoded header facts needed by callers: content size, window size, dict ID, checksum flag. The header intentionally hides all table/layout details behind opaque structs.
