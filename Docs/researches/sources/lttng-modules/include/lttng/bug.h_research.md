# Research: sources/lttng-modules/include/lttng/bug.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/bug.h`
- Defines a single convenience macro, `BUILD_RUNTIME_BUG_ON(condition)`, to turn invariant checks into either compile-time or runtime failures.
- If `condition` is compile-time constant, it emits `BUILD_BUG_ON(condition)`; otherwise it emits `BUG_ON(condition)`. Constant false conditions compile away.
- Integration role is defensive programming in utility headers like `align.h`, where callers may pass constants or runtime values and the code wants the strongest possible check in both cases.
- Risks/study notes: this header assumes `BUILD_BUG_ON` and `BUG_ON` are already available from surrounding kernel includes; it does not include the defining kernel headers itself.
