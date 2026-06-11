# Research: sources/mold/third-party/zstd/tests/legacy.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/legacy.c`
- Purpose: validates that legacy zstd frame versions still decompress correctly through simple, streaming, and frame-inspection APIs.
- Important symbols/configuration: embedded `COMPRESSED` and `EXPECTED` fixtures; `testSimpleAPI()`, `testStreamingAPI()`, `testFrameDecoding()`; uses `ZSTD_decompress`, `ZSTD_initDStream`/`ZSTD_decompressStream`, `ZSTD_decompressBound`, and `ZSTD_findFrameCompressedSize`.
- Dependencies/integration: depends on `zstd.h` and `zstd_errors.h`; requires build-time legacy support in libzstd.
- Risks/study notes: if compiled without legacy support it explicitly reports `ZSTD_error_prefix_unknown`. The embedded fixture set is the whole test value here.
