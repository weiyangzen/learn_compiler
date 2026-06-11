# Research: sources/mold/third-party/tbb/src/tbb/itt_notify.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/itt_notify.h`
- Purpose: declares ITT integration types/macros and abstracts them away when instrumentation is disabled.
- Important symbols: `tchar`, `_T`, `ITT_NOTIFY`, `ITT_SYNC_CREATE`, `ITT_TASK_GROUP`, `ITT_TASK_BEGIN`, `ITT_TASK_END`, `__TBB_load_ittnotify`.
- Dependencies: `_config.h`, vendor `tools_api/ittnotify.h` and legacy headers when enabled.
- Integration role: lets internal code emit ITT events without scattering feature checks.
- Risks: macro-based interface hides side effects and types; Windows temporarily defines/undefines `_T`/`UNICODE`, so include-order discipline matters.
