# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-util-private.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-util-private.h`
- Purpose: private portability layer for libc/syscall differences and small helpers used across reader/writer/platform code.
- Important symbols/configuration: `TEMP_FAILURE_RETRY`, `sysprof_malloc0()`, wrappers such as `_sysprof_pread`, `_sysprof_pwrite`, `_sysprof_write`, `_sysprof_sendfile`, `_sysprof_strlcpy`, `_sysprof_reallocarray`, plus Linux direct-macro fast paths.
- Dependencies/integration: included by writer, collector, and platform code to normalize I/O, allocation, and string-copy behavior across Linux, Windows, and other Unix-like platforms.
- Risks/study notes: GNU statement-expression `TEMP_FAILURE_RETRY` is non-portable C; fallback declarations rely on matching implementations in `sysprof-capture-util.c`. Since it is private, ABI pressure is low, but behavior here directly affects file correctness and error propagation.
