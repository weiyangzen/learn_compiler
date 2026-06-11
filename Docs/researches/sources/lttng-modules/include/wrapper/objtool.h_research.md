# Research: sources/lttng-modules/include/wrapper/objtool.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/objtool.h`
Compatibility layer for objtool/frame annotations. It conditionally includes the right kernel header and normalizes `LTTNG_STACK_FRAME_NON_STANDARD(func)`.
This is primarily build/tooling support for special stack-frame functions. Low runtime relevance, but important for objtool/unwinder correctness.
