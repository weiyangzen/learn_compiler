# Research: sources/lttng-modules/include/wrapper/inline_memcpy.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/inline_memcpy.h`
Very small compatibility shim that defines `inline_memcpy` as `memcpy` if no arch-specific inline version exists. It supports the optimized backend copy path.
No major risks beyond whichever semantics the architecture/kernel expose for `inline_memcpy`.
