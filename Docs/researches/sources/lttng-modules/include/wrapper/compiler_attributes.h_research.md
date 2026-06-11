# Research: sources/lttng-modules/include/wrapper/compiler_attributes.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/compiler_attributes.h`
Compatibility layer for compiler attribute macros, mainly `fallthrough`. It includes kernel `compiler_attributes.h` when available and otherwise defines `lttng_fallthrough` as a dummy statement/comment.
Purpose is to keep warning-clean switch fallthrough annotations across kernels. Risk is minimal.
