# Research: sources/lttng-tools/src/common/event-expr/event-expr.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-expr/event-expr.cpp`
- Purpose: creates, compares, destroys, serializes-to-bytecode, and MI-serializes event capture expressions such as payload fields, channel context fields, app context fields, and array elements.
- Important symbols: constructors `lttng_event_expr_*_create`, getters, `lttng_event_expr_is_equal`, `destroy`, recursive `event_expr_to_bytecode_recursive`, and `lttng_event_expr_mi_serialize`.
- Dependencies/integration/risks: bridges high-level capture descriptors to bytecode ops from `common/bytecode`; array-element nodes own their parent expression recursively; unsupported/unknown expression types generally `abort()`, so type coverage must stay aligned with the public enum and bytecode VM.
