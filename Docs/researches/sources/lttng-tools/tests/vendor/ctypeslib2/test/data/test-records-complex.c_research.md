# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records-complex.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records-complex.c`
Purpose: complex anonymous record fixture with nested anonymous structs/unions, named anonymous fields, and packed inner anonymous structs. It defines `complex1` through `complex6` and pointer typedefs.

Integration: drives anonymous-name generation, nested record registration, `_anonymous_` exposure in generated ctypes, and packed-layout handling. Risk is high because these shapes depend on subtle name synthesis rules from `get_unique_name()`.
