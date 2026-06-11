# Research: sources/lttng-ust/include/lttng/ust-libc-wrapper.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-libc-wrapper.h`
Purpose: exposes the malloc-wrapper constructor used for early libc-wrapper initialization. Important symbol is `lttng_ust_libc_wrapper_malloc_ctor()` marked as a constructor, with comments explaining weak override behavior when `liblttng-ust-wrapper-libc` is preloaded. Integration role is cross-DSO init ordering before threads start; risk is dependence on weak-symbol and preload semantics.
