# Research: sources/lttng-ust/src/common/dynamic-type.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/dynamic-type.h`
Purpose: declaration side of the dynamic-type facility. It defines the `enum lttng_ust_dynamic_type` numeric space and hidden-visibility accessors returning type choices, a field for a specific tag, and the tag field itself. Integration role is the compile-time contract paired with `dynamic-type.c`. Study note: `_NR_LTTNG_UST_DYNAMIC_TYPES` is both bound and serialization table size.
