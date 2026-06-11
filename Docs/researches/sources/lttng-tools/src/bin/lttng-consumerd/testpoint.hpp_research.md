# Research: sources/lttng-tools/src/bin/lttng-consumerd/testpoint.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/testpoint.hpp`
Purpose: declares an internal testpoint for the consumerd data thread. Symbols/config: `TESTPOINT_DECL(consumerd_data_thread_poll)`. Depends on common testpoint infrastructure. Integration role: hook for tests/fault injection around polling behavior. Risks/study notes: ABI/name stability matters only to the testpoint system, not public users.
