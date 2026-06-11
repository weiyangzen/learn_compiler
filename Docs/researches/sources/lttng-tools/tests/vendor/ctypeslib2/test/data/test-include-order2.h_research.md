# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-include-order2.h

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-include-order2.h`
Purpose: include-order fixture that imports `test-include-order1.h` and declares `extern foo f;`. It tests whether generated code emits `struct_foo_s` before variable `f`.

Integration: specifically used by repeated CLI ordering tests to catch nondeterministic output.
