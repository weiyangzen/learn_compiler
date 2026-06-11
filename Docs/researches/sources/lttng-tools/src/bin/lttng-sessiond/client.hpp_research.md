# Research: sources/lttng-tools/src/bin/lttng-sessiond/client.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/client.hpp`
- Purpose: declares client-thread startup and consumer start helpers.
- Important symbols: `launch_client_thread()` and `start_consumerd(struct consumer_data *)`.
- Dependencies: `consumer.hpp` and `thread.hpp`.
- Integration role: small public surface for sessiond bootstrap code to start its control socket thread and consumer daemons.
- Risks and study notes: ownership/lifetime details are entirely in the implementation; the header is intentionally minimal.
