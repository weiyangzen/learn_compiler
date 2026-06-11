# Research: sources/lttng-tools/tests/regression/tools/client/test_reclaim_memory.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/client/test_reclaim_memory.py`
- Validates the `lttng reclaim-memory` command in both blocking and `--no-wait` modes.
- Sets up a UST session/channel, triggers a test app, invokes `reclaim-memory -u <channel>`, and parses MI XML to ensure the target channel reports a numeric `reclaimed_subbuffers` value.
- Depends on `lttngtest`, MI XML stability, and the in-tree wait-trace test app.
- Study note: this is mainly a command/MI contract test; it does not assert a specific reclaimed count, only that the field exists and is parseable.
