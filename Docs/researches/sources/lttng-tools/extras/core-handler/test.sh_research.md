# Research: sources/lttng-tools/extras/core-handler/test.sh

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/core-handler/test.sh`
End-to-end demo script that creates a snapshot session, enables `sched_switch`, starts tracing, crashes the sample binary, then stops and destroys the session. It ties together `crash`, `handler.sh`, and the external `lttng` CLI via `LTTNG_BIN`. Risks are environmental: requires working sessiond/kernel tracing, writable `/tmp/lttng`, and enough privilege for kernel events and core handling.
