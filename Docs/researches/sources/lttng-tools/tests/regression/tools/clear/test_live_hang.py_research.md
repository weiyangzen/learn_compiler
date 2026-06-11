# Research: sources/lttng-tools/tests/regression/tools/clear/test_live_hang.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/clear/test_live_hang.py`
- Regression for a live-viewer hang scenario after destroying a cleared session with no data.
- Flow is: create live session, enable UST events, start/stop/clear session, connect a live viewer, destroy the session, and assert the viewer exits.
- Depends on `lttngtest`, relayd/live viewer support, and the wait-trace test application.
- Study note: coverage is intentionally behavioral and coarse; it does not inspect trace contents, only that the live client terminates, and several imports (`socket`, `subprocess`, `bt2`) are unused.
