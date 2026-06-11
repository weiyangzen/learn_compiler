# Research: sources/lttng-tools/include/lttng/event-expr-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-expr-internal.hpp`
Purpose: internal representation of event expressions used by capture descriptors and filter-related features. Important symbols: base `lttng_event_expr` with type tag; concrete structs for payload/context/app-specific/array-element references; `lttng_event_expr_is_lvalue()`; bytecode and MI serializers. Dependencies: public event-expression API, common asserts/macros, opaque bytecode/MI writer. Integration role: gives internal code a typed AST-like structure that can be serialized into bytecode and machine interface output. Risks/study notes: only reference-style expressions are visible here, not general arithmetic/boolean expressions; array-element expressions own their parent expression, so nesting and lifetime are tree-structured.
