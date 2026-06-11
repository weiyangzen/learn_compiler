# Research: sources/lttng-tools/tests/regression/tools/live/test_new_viewer_does_not_see_old_events.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_new_viewer_does_not_see_old_events.py`
- Purpose: checks visibility semantics for a viewer attached after some events were already produced, using both `bt2` bindings and `babeltrace2` CLI.
- Important symbols: `test_with_babeltrace_bindings()`, `test_with_babeltrace_bin()`, per-PID accounting through added `VpidContextType`, and the `configurations` matrix varying viewer delay vs live timer.
- Dependencies: relayd/sessiond, `bt2`, `babeltrace2`, sockets, regex parsing, temp files, and the harness live viewer.
- Integration role: verifies live timer behavior determines whether pre-attach events are visible to new viewers.
- Risks: several timing loops are open-ended; the CLI path shells out repeatedly to detect connected clients; this file reaches into viewer internals (`viewer._drain()`).
- Study note: this is the clearest executable explanation of “old events” semantics in the live path.
