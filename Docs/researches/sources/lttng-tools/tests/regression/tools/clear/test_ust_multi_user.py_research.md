# Research: sources/lttng-tools/tests/regression/tools/clear/test_ust_multi_user.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/clear/test_ust_multi_user.py`
- Snapshot-based destructive test that verifies `lttng clear` empties per-UID buffers even when multiple users have traced applications.
- Creates dummy users, runs one traced app per user, confirms snapshot counts before and after the app runs, clears the session, and checks that a later snapshot is empty.
- Depends on root plus destructive-test enablement, `lttngtest.create_dummy_user()`, snapshot sessions, and per-UID UST buffering.
- Study note: the test assumes `create_dummy_user()` returns `(uid, user)` tuples and validates only aggregate counts, not per-user stream identity.
