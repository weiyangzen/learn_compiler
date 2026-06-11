# Research: sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile-fast.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile-fast.c`
Implements GCC `-finstrument-functions` hooks `__cyg_profile_func_enter/exit` and emits tracepoints with only the instrumented function address. The `no_instrument_function` attribute prevents recursion; integration depends entirely on the tracepoint provider declared in the paired header.
