# Research: sources/mold/third-party/tbb/src/tbb/thread_dispatcher.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher.h`
- Purpose: declaration of `thread_dispatcher`, the TBB-side RML client and multi-arena worker allocator.
- Important symbols/config: inherits `rml::tbb_client`; exposes client registration/unregistration, demand queries, `process`, `release`, and stack-size/hard-limit accessors; internal state includes per-priority intrusive lists protected by `d1::rw_mutex`, ABA epoch, hard worker limit, stack size, and RML server pointer.
- Dependencies/integration/risk: sits between `threading_control`, arenas, and RML. ABI/study note: `version()` returns `0` here, while `rml_tbb.cpp` separately defines `CLIENT_VERSION = 2` for factory negotiation; that split is worth tracing when studying versioning semantics.
