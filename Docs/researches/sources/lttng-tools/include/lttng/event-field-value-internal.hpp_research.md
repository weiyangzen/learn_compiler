# Research: sources/lttng-tools/include/lttng/event-field-value-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-field-value-internal.hpp`
Purpose: internal tagged-union hierarchy and constructors for captured event field values. Important symbols: concrete structs for ints, enums-with-label-arrays, reals, strings, arrays, and BLOBs; creation/append/destroy helpers; internal enum-label accessors. Dependencies: public field-value API and common dynamic-pointer-array support. Integration role: runtime container for evaluation-captured values returned by event-rule-match evaluations; arrays also encode unavailable elements using `NULL`. Risks/study notes: unavailable array elements are represented structurally, not with a separate wrapper type; enum label support is internal-only because kernel tracer metadata is opaque to the rest of the stack.
