# Research: sources/mold/third-party/tbb/src/tbbmalloc/Customize.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/Customize.h`
Customization layer for `tbbmalloc`: connects allocator code to TBB assertions, low-level utilities, optional ITT instrumentation, malloc proxy hooks, and aggregator abstractions.

- Important symbols/configuration: `MALLOC_ASSERT`/`MALLOC_ASSERT_EX` map to `__TBB_ASSERT*`; `MALLOC_DEBUG` defaults to `TBB_USE_DEBUG`; `MALLOC_ITT_*` macros either call ITT sync notifications or compile to no-ops; `MALLOC_EXTRA_INITIALIZATION` invokes `rml::internal::init_tbbmalloc()`.
- Dependencies: `oneapi/tbb/detail/_utils.h`, `_assert.h`, `Synchronize.h`, `../tbb/itt_notify.h` when enabled, and `../tbbmalloc_proxy/proxy.h`; also uses TBB aggregator types.
- Integration role: central header that normalizes allocator-side infrastructure so core malloc code can stay mostly platform-agnostic and optionally instrumented.
- Risks: behavior changes substantially with `__TBB_USE_ITT_NOTIFY`, `TBB_USE_PROFILING_TOOLS`, and proxy-overload macros; weak-symbol proxy detection on Unix-like systems is linker/toolchain-sensitive.
- Study notes: if tracing allocator instrumentation or startup, this is the first header to inspect.
