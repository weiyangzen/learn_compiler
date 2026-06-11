# Research: sources/lttng-tools/tests/regression/kernel/validate_select_poll_epoll.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/kernel/validate_select_poll_epoll.py`
- Trace validator for the `select_poll_epoll` helper; parses the trace, dispatches per-event handlers dynamically, and checks payload fields against expectations derived from a JSON validation file.
- Core design is `TraceParser` plus specialized subclasses like `WorkingCases`, `PpollBig`, `PselectInvalidPointer`, and `EpollPwaitIntMax`, each populating `self.expect` and `self.recorded_values`.
- Depends on `bt2`, the validation JSON emitted by the C++ helper, and knowledge of kernel syscall tracepoint field layouts.
- Integration role is semantic trace verification rather than test generation. Risks are reliance on bt2 private message classes and tight coupling to event-field names/array truncation behavior, which can be architecture-specific.
