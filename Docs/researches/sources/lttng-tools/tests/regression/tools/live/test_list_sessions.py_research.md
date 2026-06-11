# Research: sources/lttng-tools/tests/regression/tools/live/test_list_sessions.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_list_sessions.py`
- Purpose: ensures Babeltrace 2 can list live sessions and report the correct trace format string.
- Important symbols: `_create_session()`, `_verify_session()`, and the `bt2.QueryExecutor(..., "sessions", params={"url": ...})` call against the `ctf` plugin’s `lttng-live` source.
- Dependencies: `bt2 >= 2.1.0`, relayd/sessiond, and `lttngtest.TraceFormat`.
- Integration role: cross-validates relayd’s live session listing metadata against both CTF 1.8 and CTF 2 sessions.
- Risks: assumes exactly those two sessions are distinguishable by name and trace-format; no event emission means it tests listing metadata only.
- Study note: useful reference for the Babeltrace live-session query API shape.
