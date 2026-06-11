# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_callbacks.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_callbacks.py`
Purpose: end-to-end callback interop test using the compiled `test-callbacks.so`. It verifies direct C calls, global function-pointer variables, returned function pointers, typedef’d callbacks, and callback-bearing struct binding.

Integration: proves that parsed function-pointer types become usable runtime callables, not just printable metadata.
