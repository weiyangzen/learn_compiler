# Research: sources/lttng-ust/include/lttng/ust-common.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-common.h`
Purpose: exposes public symbols from `liblttng-ust-common.so`. Important symbols are `lttng_ust_common_ctor()` marked as a constructor and `lttng_ust_common_alloc_tls()`. Integration role is explicit constructor ordering across shared libraries, per the header comment; risk is coupling to initialization sequencing.
