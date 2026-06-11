# Research: sources/lttng-tools/extras/bindings/swig/python/tests/tests.py

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/python/tests/tests.py`
`unittest` suite covering kernel and UST session flows plus a few auxiliary APIs using temporary output directories. It exercises creation, channel/event toggling, `add_context`, `channel_set_default_attr`, daemon liveness, listing domains, and start/stop cycles; test gating depends on `os.geteuid()` for kernel tests. Risks are strong environment assumptions (running daemon, available kernel tracepoints/UST providers, permissions), use of sleeps for timing, and a likely API-field mismatch in `ctx.type` given the visible SWIG struct field is `ctx`.
