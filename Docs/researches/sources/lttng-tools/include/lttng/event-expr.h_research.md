# Research: sources/lttng-tools/include/lttng/event-expr.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-expr.h`
Purpose: public API for constructing, inspecting, comparing, and destroying event expressions. Important symbols: expression type/status enums; constructors for payload/context/app-specific/array-element references; getters; equality and destroy functions. Dependencies: export layer and `stdbool`. Integration role: expressions are user-facing selectors for captured values and possibly other trigger-related operations. Risks/study notes: API is deliberately narrow and reference-oriented; callers must respect ownership transfer on `array_field_element_create()` and the borrowed lifetime of returned strings/subexpressions.
