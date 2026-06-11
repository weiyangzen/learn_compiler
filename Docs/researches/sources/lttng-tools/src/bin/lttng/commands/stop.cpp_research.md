# Research: sources/lttng-tools/src/bin/lttng/commands/stop.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/stop.cpp`
- Implements `lttng stop`, supporting direct session names, glob/all selection, optional non-waiting stop behavior, and MI output.
- Key symbols are `stop_tracing(const char *)`, which invokes `lttng_stop_tracing_no_wait()` and optionally polls `lttng_data_pending()`, and `stop_tracing(const session_spec&)`, which iterates matching sessions. Dependencies include session listing helpers, liblttng control APIs, and `print_session_stats()` from `utils.cpp`.
- Its integration role mirrors `start.cpp` but with extra drain/wait logic. Study the polling loop and status mapping closely: the command treats some control errors as recoverable when using glob/all, but fatal sessiond loss stops the whole operation.
