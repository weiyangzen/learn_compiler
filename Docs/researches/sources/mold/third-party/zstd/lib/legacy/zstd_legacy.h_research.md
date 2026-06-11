# Research: sources/mold/third-party/zstd/lib/legacy/zstd_legacy.h

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_legacy.h`
Purpose: header-only compatibility layer for decompressing legacy zstd frame versions and managing legacy streaming contexts.

Important symbols/configuration:
- `ZSTD_LEGACY_SUPPORT` defaults to `8`; conditional includes enable older versions `v01` through `v07` when support threshold is low enough.
- Version detection: `ZSTD_isLegacy()`.
- Size/frame helpers: `ZSTD_getDecompressedSize_legacy()`, `ZSTD_findFrameSizeInfoLegacy()`, `ZSTD_findFrameCompressedSizeLegacy()`.
- One-shot decode: `ZSTD_decompressLegacy()`.
- Streaming support: `ZSTD_freeLegacyStreamContext()`, `ZSTD_initLegacyStream()`, `ZSTD_decompressLegacyStream()`.

Dependencies:
- zstd internal/common headers plus version-specific legacy headers `zstd_v01.h` ... `zstd_v07.h`.

Integration role:
- Lets newer library code recognize and route older frame formats to version-specific decoders without exposing separate APIs to callers.
- Provides both buffer-based and streaming compatibility paths.

Risks:
- Macro-controlled compilation changes which legacy versions are actually supported; behavior is build-config sensitive.
- Version 1–3 streaming decompression is explicitly unsupported here.
- The file uses `MEM_STATIC` inline definitions in a header, so compile units get their own copies.

Study notes:
- The support model is inverted: lower `ZSTD_LEGACY_SUPPORT` values include more old versions.
- Several helpers sanitize `NULL` pointers by redirecting to a dummy byte to protect older decoder code paths.
