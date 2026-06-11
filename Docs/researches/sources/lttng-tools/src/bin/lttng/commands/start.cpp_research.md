# Research: sources/lttng-tools/src/bin/lttng/commands/start.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/start.cpp`
- Implements `lttng start`, including single-session, glob, and `--all` modes, plus a preflight warning about insufficient shared-memory backing for UST-like domains.
- Core symbols are `estimate_session_minimum_shm_size()`, `warn_on_small_client_shm()`, `start_tracing(const char *)`, `start_tracing(const session_spec&)`, and `cmd_start()`. Dependencies include CLI session enumeration in `utils.cpp`, liblttng control APIs, `statvfs`/`shm_open`, and MI output helpers.
- Integration role is broader than a thin wrapper: it combines session selection, runtime diagnostics, start execution, and MI reporting. Risk/study areas are exception-based error flow, the heuristic nature of SHM estimation, and domain filtering that skips unsupported domains rather than failing.
