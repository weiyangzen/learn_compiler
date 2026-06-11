# Research: sources/lttng-ust/src/common/align.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/align.h`
Purpose: alignment/page-size helpers. Important macros are `LTTNG_UST_PAGE_SIZE`, `LTTNG_UST_PAGE_MASK`, and `LTTNG_UST_ALIGN`; page size comes from `sysconf(_SC_PAGE_SIZE)` or `PAGE_SIZE`. Integration role is low-level buffer/shared-memory layout math. Risk: `LTTNG_UST_PAGE_SIZE` may be a function call, not a constant, so callers must treat it as runtime-valued.
