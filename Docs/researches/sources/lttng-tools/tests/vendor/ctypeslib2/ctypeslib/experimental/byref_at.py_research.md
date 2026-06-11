# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/experimental/byref_at.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/experimental/byref_at.py`
Purpose: exploratory ctypes recreation of CPython’s internal `PyCArgObject` layout for `byref()` argument objects. It defines `value` as a `Union`, `PyCArgObject` as a `Structure`, asserts its size matches `type(byref(c_int())).__basicsize__`, and prints offsets/fields.

Dependencies/integration: standalone experimental script using raw `ctypes` and CPython object layout assumptions; not wired into the main parser/codegen flow. Risks are high: it depends on interpreter internals, `object.__basicsize__`, and layout details that are ABI- and version-sensitive.
