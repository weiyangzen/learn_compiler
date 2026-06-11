# Research: sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.hpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.hpp`
Purpose: declaration for the channel-memory-usage query helper.

Important symbols/configuration: exports `commands::get_channel_memory_usage()` returning `std::vector<stream_memory_usage_group>` keyed by locked session, domain, and channel name.

Dependencies: relies on `channel-memory-types.hpp`, domain/session abstractions, and `c_string_view`.

Integration role: narrow interface used by sessiond command paths that need structured usage data without exposing orchestrator internals directly.

Risks: none in the header itself beyond the implicit requirement that callers hold a valid locked session and choose a supported domain.

Study notes: the return type signals grouping is important; memory usage is not a flat per-channel number but grouped stream data.
