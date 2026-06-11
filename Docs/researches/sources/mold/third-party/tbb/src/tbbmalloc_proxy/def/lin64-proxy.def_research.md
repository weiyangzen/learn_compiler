# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/def/lin64-proxy.def

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/def/lin64-proxy.def`
Purpose: Linux 64-bit version script for proxy exports. Important difference from 32-bit file: 64-bit `new/delete` manglings use `_Znam`/`_Znwm` instead of 32-bit forms, while the rest of the malloc-family export surface is similar. Integration role: same as `lin32-proxy.def`, but for 64-bit C++ ABI. Risks/study notes: incorrect manglings would silently break operator replacement; local wildcards intentionally hide `rml`, `tbb`, and `__TBB` internals.
