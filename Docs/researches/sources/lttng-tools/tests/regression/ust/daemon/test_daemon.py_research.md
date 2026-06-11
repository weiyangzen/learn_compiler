# Research: sources/lttng-tools/tests/regression/ust/daemon/test_daemon.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/daemon/test_daemon.py`
- Purpose: verifies that pre-daemon and post-daemon-child tracepoints are attributed to the expected parent and child PIDs.
- Important symbols: reads `parent_pid`/`child_pid` from subprocess stdout, then partitions decoded events by `pid` payload field and checks exact presence/absence expectations.
- Dependencies/integration: depends on `daemon` binary stdout format, `bt2` event iteration, and `lttngtest` environment/session helpers.
- Risks/study notes: it relies on the event payload containing `"pid"` and on direct access to `daemon_process._process.stdout`, which is a private-ish wrapper detail.
