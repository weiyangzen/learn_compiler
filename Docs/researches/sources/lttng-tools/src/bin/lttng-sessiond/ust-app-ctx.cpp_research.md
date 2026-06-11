# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-ctx.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-ctx.cpp`
Implements `app_context` destruction and the helper `is_context_redundant()`. Destructor releases the tracer-side context object through the app command socket with error logging; redundancy logic currently suppresses explicit CPU-ID context for per-CPU channels because packet headers already provide it. Integration role: per-channel UST context ownership and a small optimization/filtering rule. Study note: comments warn the redundancy helper is for avoiding tracer registration, not for filtering internally-added sessiond contexts.
