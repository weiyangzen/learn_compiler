# Research: sources/mold/third-party/zstd/programs/benchzstd.c

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/benchzstd.c`
- Purpose: implements in-memory zstd benchmarking for compression, decompression, synthetic data, and file-backed benchmark loading. It is the executable-side orchestration around `ZSTD_CCtx`/`ZSTD_DCtx`, timing helpers, and display/reporting.
- Important symbols/configuration: `BMK_initAdvancedParams()` defines defaults for mode, timing, worker count, LDM knobs, literal compression mode, and row match finder; `BMK_initCCtx()` and `BMK_initDCtx()` materialize those settings into zstd contexts; `BMK_benchMemAdvancedNoAlloc()` is the core hot path that partitions source data into blocks, runs timed compression/decompression via `BMK_benchTimedFn()`, computes speeds, and verifies decode integrity with `XXH64`.
- Dependencies: tightly coupled to `benchfn.h`/`timefn.h` timed-execution APIs, `util.h` filesystem/memory helpers, `datagen.h` and `lorem.h` synthetic corpus generation, and the static-linking-only zstd parameter surface from `../lib/zstd.h`.
- Integration role: this is the engine behind CLI benchmarking and parameter-grilling flows; `BMK_benchFilesAdvanced()` loads real files, `BMK_syntheticTest()` creates synthetic corpora, and `BMK_benchMem[Advanced]()` exposes a reusable programmatic benchmark API.
- Risks: many helpers abort/exit on internal misuse (`CHECK_Z`, `formatString_u()`), so this code is library-unfriendly; block metadata sizing depends on `fileSizes` consistency but does not fully validate sum equality; decode-only mode reallocates the result buffer based on `ZSTD_findDecompressedSize()`, so malformed or huge inputs can fail early; several static buffers / progress displays are CLI-oriented rather than thread-safe.
- Study notes: read `BMK_benchMemAdvancedNoAlloc()` as the central control loop; note the split between benchmark setup (`BMK_benchParams_t`) and timed execution, and the special handling for decode-only mode where the source is treated as precompressed frames.
