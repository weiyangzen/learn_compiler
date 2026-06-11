# Research: sources/lttng-tools/tests/regression/ust/exit-fast/test_exit-fast.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/exit-fast/test_exit-fast.py`
- Purpose: checks that one normal-exit event and one SIGKILL-path event are both captured.
- Important symbols: launches the app twice, collects all event messages, and validates count plus payload strings in order.
- Dependencies/integration: depends on `exit-fast` binary, `bt2` iteration, and `lttngtest` wrapper APIs.
- Risks/study notes: the second invocation expects a non-zero exit and swallows that error. The final diagnostic string mistakenly formats the second expected message with `normal_exit_message`, but the assertion itself compares against `suicide_exit_message`.
