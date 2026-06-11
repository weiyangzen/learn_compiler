# Research: sources/mold/third-party/tbb/test/common/utils_dynamic_libs.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils_dynamic_libs.h`
Dynamic-library loading helpers for tests that inspect runtime linkage. It computes platform/debug-specific library names (`MALLOCLIB_NAME1/2`, `TEST_LIBRARY_NAME`), wraps `LoadLibrary`/`dlopen` and `FreeLibrary`/`dlclose`, and provides typed symbol lookup with `GetAddress`. It is active only under `__TBB_DYNAMIC_LOAD_ENABLED`; study note: ABI-facing details here are the constructed library names and symbol-resolution behavior across OSes.
