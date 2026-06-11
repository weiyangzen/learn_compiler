# Research: sources/mold/third-party/zstd/lib/compress/zstdmt_compress.h

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstdmt_compress.h`
Internal header for the multithreaded compressor context. It exposes creation, teardown, sizing, stream init/compress, flush visibility, frame progression, and limited live parameter updates for use by `zstd_compress.c`.

Important symbols/configuration:
- `ZSTDMT_CCtx`: opaque MT compression context type.
- Limits/macros: `ZSTDMT_NBWORKERS_MAX`, `ZSTDMT_JOBSIZE_MIN`, `ZSTDMT_JOBLOG_MAX`, `ZSTDMT_JOBSIZE_MAX`.
- Core APIs: `ZSTDMT_createCCtx_advanced()`, `ZSTDMT_freeCCtx()`, `ZSTDMT_initCStream_internal()`, `ZSTDMT_compressStream_generic()`, `ZSTDMT_toFlushNow()`, `ZSTDMT_updateCParams_whileCompressing()`, `ZSTDMT_getFrameProgression()`.

Dependencies:
- Pulls `size_t` from `zstd_deps.h`.
- Defines `ZSTD_STATIC_LINKING_ONLY` before including `zstd.h` to access internal parameter types like `ZSTD_CCtx_params`.

Integration role:
- Narrow private interface between the public compressor frontend and the MT implementation.
- Documents that callers should prefer normal `ZSTD_compress2` / `ZSTD_compressStream2`; direct use is internal and contingent on `ZSTD_MULTITHREAD`.

Risks:
- This header exposes compile-time limits that affect ABI-visible behavior inside the library build.
- The `ZSTD_STATIC_LINKING_ONLY` include contract matters; misuse outside internal code would be fragile.

Study notes:
- Use this header as the API map before reading `zstdmt_compress.c`.
- The comments clearly distinguish historical exposure from current intended internal-only use.
