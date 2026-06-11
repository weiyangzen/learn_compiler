# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_record.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_record.py`
Purpose: detailed record ABI suite for sizes, padding fields, nested anonymous records, forward declarations, flexible arrays, incomplete structs, ordering, and anonymous unions. It combines file-based and inline-source fixtures across x86/x86_64.

Integration role: this is the closest thing to a full specification for record translation behavior and generated ctypes ergonomics (`_anonymous_`, synthetic field/type names). Risks concentrate around anonymous naming stability and flexible-array offsets.
