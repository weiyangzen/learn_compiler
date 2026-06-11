# Research: sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/lttng_ust_python.h`
Tracepoint-provider definition for Python logging events. The schema captures formatted time, message, logger/function, line, level, thread id, and thread name; study note: integer fields are declared as unsigned in the CTF fields even though the function signature uses `int`.
