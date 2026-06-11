# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/proxy_overload_osx.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/proxy_overload_osx.h`
Purpose: macOS malloc-zone interposition shim, adapted from Google code, that registers a `tbbmalloc` zone. Important symbols: noop/introspection helpers, `impl_malloc_usable_size`, `impl_free_definite_size`, `system_zone`, and static constructor `DoMallocReplacement`. Dependencies: macOS malloc zone APIs, Mach APIs, and safer size/free helpers exported from `tbbmalloc`; actual `impl_malloc/calloc/free/realloc/memalign/valloc` bodies come from `proxy.cpp`. Integration role: makes TBB the default allocator zone by registering its zone and re-registering the prior system zone afterward. Risks/study notes: static constructor side effects are invasive; zone discovery depends on probing a sample `malloc(1)` allocation; many introspection operations are stubbed, so tooling expectations may differ from system allocator behavior.
