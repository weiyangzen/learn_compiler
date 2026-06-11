# Research: sources/lttng-tools/tests/regression/kernel/test_event_disable.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/kernel/test_event_disable.py`
- Python regression suite for kernel event disable semantics using the in-tree `lttngtest` client API.
- Tests cover disabling one named event, disabling all rules, erroring on non-existent rules, re-enabling after disable, and disabling multiple syscall rules that share a name but differ by filter.
- Depends on `lttngtest`, root privileges, and a sessiond-enabled environment with kernel tracing available.
- Integration role is high-level API/CLI behavior validation for rule state transitions; study note is that it checks rule-list state rather than emitted trace contents.
