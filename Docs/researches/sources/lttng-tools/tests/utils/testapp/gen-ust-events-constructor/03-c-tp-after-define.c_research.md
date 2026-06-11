# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-c-tp-after-define.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-c-tp-after-define.c`
Purpose: C TU emitting constructor/destructor tracepoints from a translation unit that is compiled after the provider-definition TU.

Important symbols/configuration: `test_constructor3()` / `test_destructor3()` call `tracepoint(tp, constructor_c_across_units_after_define)` and matching destructor event.

Dependencies/integration: complements `02-c-define-tp.c` in the across-unit-after-define scenario.

Risks: again depends on inter-TU provider linkage and constructor execution order.

Study notes: this is the “after define” mirror of file 01 for C.
