# Research: sources/lttng-tools/src/common/consumer/consumer-testpoint.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-testpoint.hpp`
- Purpose: declares internal consumer-daemon testpoints for thread-level fault injection or test instrumentation.
- Important symbols/configuration: `TESTPOINT_DECL(...)` for `consumerd_thread_channel`, `consumerd_thread_metadata`, `consumerd_thread_data`, `consumerd_thread_data_poll`, and `consumerd_thread_sessiond`.
- Dependencies: only `common/testpoint/testpoint.hpp`.
- Integration role: provides named hooks for tests around major consumer threads without polluting production control flow in this header.
- Risks: none visible in this file beyond testpoint misuse elsewhere.
- Study notes: useful breadcrumb when reading code paths that gate behavior on testpoints.
