# Research: sources/lttng-ust/src/common/logging.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/logging.h`
- Defines the internal logging API, runtime enablement checks, and signal-safe log emission macros used across the tracer.
- Important pieces are log/critical-action enums, `lttng_ust_logging_debug_enabled()`, `lttng_ust_logging_abort_on_critical_enabled()`, and macros `DBG`, `WARN`, `ERR`, `CRIT`, `PERROR`, `BUG_ON`, `WARN_ON`.
- Dependencies are `patient.h` for retrying writes, `compat/tid.h`, `safe-snprintf.h`, URCU shared loads, and public `lttng/ust-utils.h` stringification helpers.
- Risks/study notes: logs are only emitted when debug is enabled; `CRIT` may `abort()`, macros embed file/line/function data, and signal-safety constraints explain the fixed buffer and write-only stderr path.
