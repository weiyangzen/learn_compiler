# Research: sources/mold/third-party/zlib/contrib/testzlib/testzlib.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/testzlib/testzlib.c`
- Purpose: Windows-only benchmarking/demo tool for zlib deflate/inflate throughput and correctness on a file.
- Important symbols: timing helpers around `QueryPerformanceCounter`, `GetTickCount`, and `RDTSC`; `ReadFileMemory()` loads the file; `main()` compresses and inflates in block-sized chunks.
- Dependencies/config: hard depends on `windows.h` and Windows integer/timing APIs; uses `min()` and inline assembly or `__rdtsc` depending on target architecture.
- Integration role: not library code, but a perf/regression aid for zlib behavior under chunked streaming APIs.
- Risks: no cleanup of allocated buffers before exit; limited portability; assumes x86/x64 timing primitives or degrades to zeroed stubs; does not rigorously check zlib return codes from init/end paths.
- Study notes: the compression loop shows streaming `deflate(..., Z_SYNC_FLUSH)` until the final `Z_FINISH`, while decompression mirrors chunked `inflate(..., Z_SYNC_FLUSH)`.
