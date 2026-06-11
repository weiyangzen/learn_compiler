# Research: sources/mold/third-party/zstd/programs/util.c

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/util.c`
Purpose: large portability/utilities implementation for file metadata, path handling, filename-table management, directory expansion, mirrored output dirs, console checks, human-readable sizes, and CPU core counting. Key symbols/config: `CONTROL`, global display/trace flags, `UTIL_*stat`, `UTIL_createExpandedFNT()`, mirror helpers, fake console toggles, `UTIL_countCores()`. Dependencies: `util.h`, broad libc/syscall surface, plus `platform.h` behavior via header ordering. Integration: this is core infrastructure for `zstdcli.c`, tracing, tests, and file-processing logic. Risks/study notes: many global flags are process-global and not thread-safe; `CONTROL` aborts process instead of propagating errors; recursive directory walking and path mirroring are platform-sensitive and security-relevant (`..` filtering is explicit but narrow).
