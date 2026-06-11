# Research: sources/lttng-modules/include/wrapper/writeback.h

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/include/wrapper/writeback.h`
Purpose: abstracts access to the kernel dirty writeback limit for LTTng across export-policy differences. Important symbols: `wrapper_global_dirty_limit()` plus compile-time canary `__canary__global_wb_domain()`, with `CONFIG_KALLSYMS_ALL` path caching `global_wb_domain` via `kallsyms_lookup_dataptr()` and fallback path reading exported `global_dirty_limit`. Dependencies/integration: depends on kallsyms or `<linux/writeback.h>` and isolates ABI drift around `global_wb_domain`. Risks/study notes: returns `0` on lookup failure, which is safe but may distort heuristics if callers treat it as a real limit.
