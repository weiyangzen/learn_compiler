# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_cpp.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_cpp.py`
Purpose: C++ feature tests around namespaces, class generation, and inheritance flattening. It verifies parsed classes are registered and that base-class fields appear on derived classes.

Integration/risk: confirms `NAMESPACE` handling suppresses “not handled” logs and that class layouts survive unhandled C++-specific child cursors like methods/access specifiers.
