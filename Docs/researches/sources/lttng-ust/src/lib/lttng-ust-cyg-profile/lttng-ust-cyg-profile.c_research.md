# Research: sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-cyg-profile/lttng-ust-cyg-profile.c`
Same instrumentation-hook pattern as the fast variant, but records both `this_fn` and `call_site`. This is richer but likely costlier; correctness still depends on avoiding self-instrumentation.
