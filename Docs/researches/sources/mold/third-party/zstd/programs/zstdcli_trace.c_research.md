# Research: sources/mold/third-party/zstd/programs/zstdcli_trace.c

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/zstdcli_trace.c`
Purpose: optional CSV trace logger that hooks zstd’s weak trace callbacks. Key symbols: `TRACE_enable()`, `TRACE_finish()`, `TRACE_log()`, override exports `ZSTD_trace_*_{begin,end}` guarded by `#if ZSTD_TRACE`. Dependencies: `timefn.h`, `util.h`, `../lib/zstd.h`, `../lib/common/zstd_trace.h`, `threading.h`. Integration: activated from CLI `--trace`; records compression/decompression metadata and duration. Risks/study notes: uses global file/mutex state; `ratio` divides by `compressedSize` without a visible zero guard; asserts hard-require CLI/library version match.
