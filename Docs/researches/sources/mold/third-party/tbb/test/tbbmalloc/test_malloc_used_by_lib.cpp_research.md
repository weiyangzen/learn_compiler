# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_used_by_lib.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_used_by_lib.cpp`
- Purpose: tests allocator use across dynamic library load/unload boundaries, both when the library is loaded before worker threads run and when load/unload races with multi-threaded calls.
- Important symbols/config: dual-mode source controlled by `_USRDLL`; exported `callDll()` allocates/frees several scalable allocations; harness-side tests `LoadThreadsUnload()` and `ThreadsLoadUnload()` exercise different loader timings.
- Dependencies/integration: uses `utils::OpenLibrary`, `GetAddress`, and `CloseLibrary`; gated on `__TBB_DYNAMIC_LOAD_ENABLED` and several unsupported/sanitizer configurations. This is about allocator correctness when used by plugin/shared-library consumers.
- Risks: memory “leak” detection is again stabilization-based, so the test reports warnings rather than hard failures in some cases. Loader semantics vary by platform, so configuration guards matter.
- Study notes: the file captures a practical integration contract: TBB malloc must remain safe when code using it lives in a transient shared object.
