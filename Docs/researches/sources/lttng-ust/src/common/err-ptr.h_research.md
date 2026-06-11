# Research: sources/lttng-ust/src/common/err-ptr.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/err-ptr.h`
Purpose: Linux-kernel-style error-pointer helpers for userspace. It provides `ERR_PTR`, `PTR_ERR`, `IS_ERR_VALUE`, and `IS_ERR` with `MAX_ERRNO`-based tagging. Integration role is compact error transport through pointer-returning internal APIs. Risk: this convention only works if valid pointers cannot overlap the reserved high negative range.
