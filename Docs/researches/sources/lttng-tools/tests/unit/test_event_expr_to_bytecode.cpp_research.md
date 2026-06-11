# Research: sources/lttng-tools/tests/unit/test_event_expr_to_bytecode.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_event_expr_to_bytecode.cpp`
- Purpose: smoke-tests `lttng_event_expr_to_bytecode()` for four expression shapes: event payload field, channel context field, app-specific context field, and array element access.
- Important symbols: `lttng_event_expr_*_create()`, `lttng_event_expr_array_field_element_create()`, `lttng_event_expr_to_bytecode()`, `lttng_bytecode`, `NR_TESTS 4`.
- Dependencies: public/internal event expression headers plus `common/bytecode/bytecode.hpp`; TAP for assertions.
- Integration role: validates the expression-to-filter-bytecode compilation path used by event rule/filter infrastructure.
- Risks/study notes: only checks return code `0`; it does not inspect produced bytecode contents, ownership semantics beyond `free(bytecode)`, or invalid-input behavior.
