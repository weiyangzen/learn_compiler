# Research: sources/lttng-tools/tests/regression/tools/clear/test_disallow.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/clear/test_disallow.py`
- Minimal regression test for relayd-side refusal of `lttng clear` when `LTTNG_RELAYD_DISALLOW_CLEAR=1`.
- Creates a network-output user-space session, starts tracing, then expects `session.clear()` to raise.
- Depends on `lttngtest`, relayd/sessiond, and a live network output configuration.
- Visible risks: exception handling is a bare `except`, so unrelated failures are treated as success, and the imported `bt2` module is unused.
