# Research: sources/lttng-tools/tests/regression/tools/client/test_add_trigger.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/client/test_add_trigger.py`
- CLI/API regression suite for `lttng add-trigger`, covering invalid/valid session-consumed-size, channel-buffer-usage, and session-rotation conditions.
- Uses `client._run_cmd()` heavily, then parses `list-triggers` MI XML to verify condition type names, thresholds, session/channel names, and domain strings.
- Depends on `lttngtest`, MI XML namespace stability, and kernel-domain availability for part of the buffer-usage matrix.
- Risks: the suite is tightly coupled to exact MI tag names and text formatting, and some cleanup/error paths assume trigger naming or broad `RuntimeError` handling rather than checking more specific diagnostics.
