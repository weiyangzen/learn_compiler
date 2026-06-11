# Research: sources/lttng-tools/tests/regression/ust/type-declarations/test_type_declarations.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/type-declarations/test_type_declarations.py`
Purpose: runs `type-declarations`, captures five emitted events, and validates enum field textual mappings via `bt2`. It specifically checks global enum type declarations and auto-incremented enum values.
Study notes: dependencies are `lttngtest`, `bt2`, and the compiled app; it expects event order to be stable (`events[0]`, `events[1]`, etc.). Risk: this is order-sensitive and assumes Babeltrace stringification preserves label formatting like `"(zero)"`.
