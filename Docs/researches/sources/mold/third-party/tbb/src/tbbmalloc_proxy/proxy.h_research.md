# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/proxy.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/proxy.h`
Purpose: shared proxy configuration and exported helper declarations. Important symbols/config: `MALLOC_UNIXLIKE_OVERLOAD_ENABLED`, `MALLOC_ZONE_OVERLOAD_ENABLED`, `MALLOC_CHECK_RECURSION`, exported safer wrappers like `__TBB_malloc_safer_free`, and helper structs `orig_ptrs`/`orig_aligned_ptrs`. Dependencies: TBB config header and `size_t`; consumers also need matching exported functions from `tbbmalloc`. Integration role: common ABI boundary between proxy frontends and allocator-provided safety helpers. Risks/study notes: some APIs use weakly typed `void*` function-pointer bundles, so call-site type discipline matters.
