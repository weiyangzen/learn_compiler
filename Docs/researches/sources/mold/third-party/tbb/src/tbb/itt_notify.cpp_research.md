# Research: sources/mold/third-party/tbb/src/tbb/itt_notify.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/itt_notify.cpp`
- Purpose: loads and initializes Intel ITT instrumentation support when enabled.
- Important symbols: `__TBB_load_ittnotify`, build-dependent initialization hook macros.
- Dependencies: compile-time includes of `tools_api/ittnotify_static.c`; weak `dlopen`/`dlsym` on non-Windows.
- Integration role: runtime entry point used during initialization to turn on synchronization/thread/task profiling hooks.
- Configuration: only compiled under `__TBB_USE_ITT_NOTIFY`; build differs for TBB vs TBB malloc via `__TBB_BUILD` / `__TBBMALLOC_BUILD`.
- Risks: explicitly guards against missing `dlopen` on static binaries because the ITT tool API can crash otherwise.
