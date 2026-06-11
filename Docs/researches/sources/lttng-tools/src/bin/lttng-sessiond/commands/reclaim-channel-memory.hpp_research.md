# Research: sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.hpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.hpp`
Purpose: declaration for channel-memory reclamation entry point.

Important symbols/configuration: exports `reclaim_channel_memory()` returning `reclaim_channel_memory_result` and taking optional age threshold plus completion/cancellation callbacks.

Dependencies: uses `channel-memory-types.hpp`, `domain.hpp`, `session.hpp`, `vendor/optional.hpp`, and `std::chrono`.

Integration role: typed boundary between command logic and UST orchestrator reclaim implementation.

Risks: callback ownership and execution timing are part of the contract but not obvious from the signature alone; readers need the `.cpp` and call sites for lifecycle details.

Study notes: the `require_consumed` boolean is important; it implies reclaim policy can depend on whether data has already been consumed/output.
