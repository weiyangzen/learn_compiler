# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_lib_unload.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_lib_unload.cpp`
- Purpose: regression test ensuring dynamic allocator libraries are not unloaded prematurely and that symbol resolution uses the library implementation, not executable-local stubs.
- Important symbols/config: DLL build exports fake `scalable_*` functions that hard-fail if called, plus `anchor()` to force linkage; executable build dynamically loads allocator library, resolves `scalable_malloc/free` and aligned variants, performs allocations, closes the handle, then asserts the library remains resident.
- Dependencies: dynamic library helpers, memory-usage helper, export macros, platform loader APIs (`GetModuleHandle`/`dlsym`).
- Integration role: protects against unload-order and symbol-binding regressions in tbbmalloc proxy/shared-library deployment scenarios.
- Risks: excluded on several configurations where dynamic loading or RUNPATH handling is unreliable; memory stabilization loop assumes repeated load/use/close should stop increasing RSS.
- Study notes: the DLL half is intentionally adversarial; the real check is that the allocator library keeps itself pinned after first use.
