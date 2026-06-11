# Research: sources/lttng-ust/src/common/macros.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/macros.h`
- Miscellaneous low-level helpers used broadly across the codebase.
- Important APIs/macros are `zmalloc_populate()`, `zmalloc()`, `max_t`, `min_t`, `LTTNG_ARRAY_SIZE`, `LTTNG_UST_CALLER_IP()`, and `lttng_ust_offsetofend()`.
- `zmalloc_populate()` encodes the page-table population policy difference between `malloc()+bzero()` and `calloc()`, which ties into mapping population features elsewhere.
- Risks: `max_t`/`min_t` use GNU statement expressions, `LTTNG_UST_CALLER_IP()` is architecture-special-cased for 32-bit PPC, and callers must understand the allocation semantics when “populate” is requested.
