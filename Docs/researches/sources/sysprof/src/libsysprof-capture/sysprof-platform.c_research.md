# Research: sources/sysprof/src/libsysprof-capture/sysprof-platform.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-platform.c`
- Purpose: platform helpers for anonymous backing storage and page-size querying.
- Important symbols/configuration: `sysprof_memfd_create()` prefers `memfd_create` syscall when available, otherwise falls back to `mkostemp()` + `unlink()`. `sysprof_getpagesize()` delegates to `_sysprof_getpagesize()`.
- Dependencies/integration: used by higher-level code that wants an in-memory or tmp-backed capture file descriptor.
- Risks/study notes: fallback explicitly does not guarantee tmpfs, so “memory-backed” behavior becomes best-effort on platforms without `memfd_create`. The temporary path selection logic uses `TMPDIR`, `P_tmpdir`, then `/tmp`.
