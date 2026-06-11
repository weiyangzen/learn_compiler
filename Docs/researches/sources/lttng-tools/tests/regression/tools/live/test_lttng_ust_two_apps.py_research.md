# Research: sources/lttng-tools/tests/regression/tools/live/test_lttng_ust_two_apps.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_lttng_ust_two_apps.py`
- Purpose: checks that a connected live viewer survives two consecutive traced applications and sees all events from both.
- Important flow: create live session, connect viewer first, run first app and wait for 10 messages, run second app and wait for 20 total, then destroy the session and verify graceful disconnect.
- Dependencies: relayd/sessiond, live viewer harness, optional dummy user for `PerUID`.
- Integration role: tests stream additions and inactive/active transitions while a viewer remains attached.
- Risks: polling loops have no hard timeout; assumes exact event counts and no duplicates.
- Study note: comments document an important subtlety: “inactive” from the viewer iterator does not mean globally quiescent.
