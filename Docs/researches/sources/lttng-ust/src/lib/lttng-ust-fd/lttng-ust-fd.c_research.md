# Research: sources/lttng-ust/src/lib/lttng-ust-fd/lttng-ust-fd.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-fd/lttng-ust-fd.c`
Installs wrappers for `close`, `fclose`, `close_range`, and platform `closefrom`, resolving original libc symbols in the constructor to preserve async-signal-safety of the overrides. Integration is direct with the common fd tracker via `lttng_ust_safe_*`; the main risk is the pre-constructor window where a first call may still force symbol init, plus graceful degradation to `ENOSYS` when libc symbols are unavailable.
