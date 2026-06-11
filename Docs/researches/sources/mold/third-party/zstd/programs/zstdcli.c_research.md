# Research: sources/mold/third-party/zstd/programs/zstdcli.c

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/zstdcli.c`
Purpose: main CLI frontend for compression, decompression, listing, benchmarking, and dictionary training. Key symbols/config: display defaults, env vars `ZSTD_CLEVEL`/`ZSTD_NBTHREADS`, many parsing helpers (`readU32FromChar*`, `parse*Parameters()`), symlink-based preset behaviors (`gzip`, `zstdcat`, etc.), and the monolithic `main()`. Dependencies: `platform.h`, `util.h`, `fileio*`, optional `benchzstd.h`, `dibio.h`, `zstdcli_trace.h`, `../lib/zstd.h`. Integration: orchestrates user-facing behavior and maps parsed options into `FIO_*`, `BMK_*`, and `DiB_*` backends. Risks/study notes: option parsing is dense and stateful, with many compile-time feature gates; global CLI state and symlink mode overloading make regression testing important; numeric parsers intentionally reject unknown suffixes and are covered by CLI tests.
