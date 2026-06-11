# Research: sources/lttng-tools/extras/bindings/swig/python/tests/example.py

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/python/tests/example.py`
Example consumer of the Python binding, showing session creation, channel/event setup, start/stop, and cleanup in kernel tracing mode. It demonstrates the intended public binding surface: `Domain`, `Channel`, `Event`, `Handle`, `create`, `enable_channel`, `enable_event`, `start`, `stop`, and `destroy`. It is documentation-by-execution, but hardcodes kernel tracepoints and paths, so it is environment-dependent and not a robust portability test.
