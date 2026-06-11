# Research: sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.c`
Tiny native entry point exposing `py_tracepoint(...)`, which simply forwards logging fields into `lttng_python:event`. It is the minimal native backend expected by the Python-side agent code not shown here; study note: there is no filtering or context logic in this layer.
