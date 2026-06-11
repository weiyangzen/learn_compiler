# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_clang2py.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_clang2py.py`
Purpose: large CLI regression suite for `clang2py`. It covers stdout/file/stderr behavior, stdin input, missing arguments, multiple inputs, translation-unit errors, include policies, help/version/debug output, target flags, ordering stability, definition-location comments, and regex filtering.

Important integration points: exercises subprocess invocation through `test.util.run()`, module-level `clang2py.main()`, and emitted Python text rather than only executed namespaces. This is the best map of supported CLI surface in the subset.
