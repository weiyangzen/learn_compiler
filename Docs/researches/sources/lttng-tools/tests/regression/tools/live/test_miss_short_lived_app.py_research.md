# Research: sources/lttng-tools/tests/regression/tools/live/test_miss_short_lived_app.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/test_miss_short_lived_app.py`
- Purpose: verifies that a live viewer does not miss streams from a short-lived app when the session is destroyed immediately after app termination.
- Important flow: start live session/viewer, run one short-lived app, stop/destroy session right away, then assert the viewer still saw 10 messages.
- Dependencies: relayd/sessiond, optional dummy user for `PerUID`.
- Integration role: targets a race between live `GET_NEW_METADATA`/`GET_NEW_STREAMS` and session teardown.
- Risks: intentionally timing-dependent scenario; single `viewer.wait()` may be sensitive to harness behavior.
- Study note: docstring explicitly says this bug tends to reproduce intermittently when broken.
