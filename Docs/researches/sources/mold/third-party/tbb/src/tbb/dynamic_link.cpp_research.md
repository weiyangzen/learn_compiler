# Research: sources/mold/third-party/tbb/src/tbb/dynamic_link.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/dynamic_link.cpp`
- Purpose: shared dynamic loader utility used by TBB and OpenMP RTL to resolve optional runtime dependencies safely.
- Important symbols: `dynamic_link`, `dynamic_load`, `global_symbols_link`, `dynamic_unlink`, `dynamic_unlink_all`, `resolve_symbols`, `weak_symbol_link`, `init_dynamic_link_data`.
- Key behavior: tries three stages in order: global-scope lookup, side-by-side full-path load, then weak-symbol fallback; resolution is all-or-nothing for the requested descriptor set.
- Dependencies: `dynamic_link.h`, `environment.h`, `_template_helpers.h`, `_utils.h`, platform `dlopen`/`LoadLibrary` APIs.
- Integration role: used for optional components such as TBBbind, processor-group APIs, libiomp affinity helpers, and other runtime-coupled features.
- Configuration: gated by `__TBB_DYNAMIC_LOAD_ENABLED`, `__TBB_WEAK_SYMBOLS_PRESENT`, `_WIN32`, `__TBB_WIN8UI_SUPPORT`; loader path data is cached in `ap_data`.
- Risks: hardcoded limits (`n_desc=20`, `MAX_LOADED_MODULES=8`); path capture on POSIX falls back to current working directory for relative `dli_fname`; handle storage is process-global and manual.
