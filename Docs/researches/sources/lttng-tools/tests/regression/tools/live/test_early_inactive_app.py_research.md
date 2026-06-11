# Research: sources/lttng-tools/tests/regression/tools/live/test_early_inactive_app.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_early_inactive_app.py`
- Purpose: verifies that a live viewer does not hang when a traced UST app emitted events before session creation and then went inactive.
- Important flow: optionally creates a dummy user for `PerUID`, runs an “early” app to completion of tracing, starts a live session/viewer, runs a second app, then waits for exactly 10 received events.
- Dependencies: `lttngtest` live viewer wrapper, relayd/sessiond, destructive-test permission for dummy-user creation.
- Integration role: regression coverage for stream discovery and inactive-stream handling in live mode.
- Risks: polling on `len(viewer.messages) < 10` has no explicit timeout; exact-count assertion assumes only the late app contributes visible events.
- Study note: contrast this with `test_new_viewer_does_not_see_old_events.py`, which explores the same visibility rule more systematically.
