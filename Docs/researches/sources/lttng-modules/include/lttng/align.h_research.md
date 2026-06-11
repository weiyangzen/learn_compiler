# Research: sources/lttng-modules/include/lttng/align.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/align.h`
- Small kernel-only alignment helper header used for pointer and offset alignment calculations.
- Defines `ALIGN_FLOOR`, `PTR_ALIGN_FLOOR`, `object_align`, `object_align_floor`, `offset_align`, and `offset_align_floor`. The last two compute the adjustment needed to move to the next or previous power-of-two alignment boundary.
- Depends on `<linux/types.h>` and `<lttng/bug.h>`. `BUILD_RUNTIME_BUG_ON(...)` enforces that alignment arguments are non-zero powers of two.
- Integration role is low-level utility: these macros are intended for buffer layout and object placement code where both upward and downward alignment are needed.
- Risks/study notes: macro arguments are arithmetic expressions, so read them as compile-time code rather than functions. `offset_align_floor` is easy to misread; it returns the amount to subtract, not the aligned address itself.
