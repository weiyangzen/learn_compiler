# Research: sources/mold/third-party/tbb/test/tbb/test_adaptive_mutex.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_adaptive_mutex.cpp`
Purpose: concrete test driver for preview/adaptive `oneapi::tbb::mutex` and `rw_mutex`, reusing the generic mutex conformance header plus extra native-thread and upgrade/downgrade tests. Important configuration is `#define TBB_PREVIEW_MUTEXES 1`.
Dependencies/integration: pulls in `../conformance/conformance_mutex.h`, local `test_mutex.h`, and preview/public headers `oneapi/tbb/mutex.h` and `rw_mutex.h`; this is the integration point where generic mutex helpers are bound to real types. Risks/study notes: the file mixes `oneapi::tbb::*` and `tbb::*` namespaces, reflecting compatibility aliases; study `test_mutex.h` to understand the native-thread helper behavior that is only referenced here.
