# Research: sources/lttng-tools/src/bin/lttng-sessiond/testpoint.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/testpoint.hpp`
Declares internal `TESTPOINT_DECL(...)` hooks for thread and notifier-related fault injection/testing. Integration role: exposes named instrumentation points without implementation detail here. Study note: names map directly to specific sessiond threads/loops, useful when searching test coverage or injected failures.
