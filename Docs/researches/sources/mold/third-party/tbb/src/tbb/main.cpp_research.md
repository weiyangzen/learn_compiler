# Research: sources/mold/third-party/tbb/src/tbb/main.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/main.cpp`
- Purpose: defines global runtime state storage and the one-time initialization/shutdown flow.
- Important symbols: static storage for `governor`, `threading_control`, context propagation epoch, `__TBB_InitOnce` members, `DoOneTimeInitialization`, Windows `DllMain`.
- Dependencies: `main.h`, `governor.h`, `threading_control.h`, `environment.h`, `market.h`, `tcm_adaptor.h`, `misc.h`, `itt_notify.h`.
- Integration role: owns the global init reference count and invokes resource acquisition, cache-aligned allocator init, RML factory init, ITT init, and version printing.
- Risks: shutdown ordering is delicate, especially on Windows DLL detach; the extra init ref added by `DoOneTimeInitialization()` must be balanced exactly once.
