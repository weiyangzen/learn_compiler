# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/def/lin32-proxy.def

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/def/lin32-proxy.def`
Purpose: Linux 32-bit linker version script controlling which proxy symbols are exported. Important contents: exports C allocation APIs, GLIBC `__libc_*` hooks, `__TBB_malloc_proxy`, and 32-bit Itanium-mangled `new/delete` symbols such as `_Znaj`/`_Znwj`; hides internal TBB/rml symbols via wildcard locals. Integration role: constrains ELF symbol visibility so the proxy interposes expected APIs without leaking allocator internals. Risks/study notes: symbol list is ABI- and libstdc++-mangling-specific; obsolete interfaces like `mallinfo` are still exported for compatibility.
