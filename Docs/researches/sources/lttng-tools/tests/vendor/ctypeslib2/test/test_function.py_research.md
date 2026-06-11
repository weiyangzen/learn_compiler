# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_function.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_function.py`
Purpose: function declaration tests, especially codegen choices around unresolved libraries versus preloaded DLLs. It verifies stub generation, loaded-symbol binding, multi-function output, and variadic declaration handling.

Integration: complements callback tests by focusing on textual/runtime representation of ordinary functions. Risks include stub generation quality and variadic support limits.
