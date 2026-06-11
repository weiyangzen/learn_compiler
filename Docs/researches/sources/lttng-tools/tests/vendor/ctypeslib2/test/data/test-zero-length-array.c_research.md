# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-zero-length-array.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-zero-length-array.c`
Purpose: flexible-array/incomplete-array fixture. It defines `struct example` with trailing `details[]`, a typedef `array[]`, `struct blah` with `char varsize[]`, and `struct bar` with `char *varsize[]`.

Integration: used to validate incomplete-array representation and the record-layout fallback for clang’s `-2` field offsets. Study note: handler code explicitly special-cases these cases.
