# Research: sources/mold/third-party/zstd/programs/fileio_common.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio_common.h`
- Purpose: shared macros/utilities for file IO modules.
- Important symbols/configuration: display macros (`DISPLAYLEVEL`, `DISPLAY_PROGRESS`, `DISPLAY_SUMMARY`), refresh-rate gating for progress updates, `EXM_THROW`/`CHECK` wrappers, numeric size macros, and `LONG_SEEK`/`LONG_TELL` portability shims for large-file seeking across libc/Windows variants.
- Dependencies: depends on `fileio_types.h`, `platform.h`, `timefn.h`, and zstd error helpers reachable through callers.
- Integration role: normalizes logging, fatal-error behavior, progress semantics, and large-file seek behavior across `fileio.c` and `fileio_asyncio.c`.
- Risks: macro-heavy style can obscure control flow; `EXM_THROW` exits the process; progress/display behavior depends on global `g_display_prefs` and `g_displayClock`.
- Study notes: this header is operationally important despite being “just macros” because it defines the user-visible error/reporting model and the portability layer for frame-listing seeks.
