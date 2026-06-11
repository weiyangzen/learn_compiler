# Research: sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.cpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.cpp`
Purpose: thin orchestration wrapper for initiating channel-memory reclamation.

Important symbols/configuration: mirrors the validation pattern from the usage query helper. `reclaim_channel_memory()` accepts `reclaim_older_than_age`, `require_consumed`, and completion/cancellation callbacks, rejects kernel domain, validates agent default channel names, resolves the channel config, and delegates to `session->get_ust_orchestrator().reclaim_channel_memory(...)`.

Dependencies: depends on the UST orchestrator reclaim API, optional duration type, channel-memory result/callback types, session domain lookup, and exception/logging helpers.

Integration role: it is the lower-level operation used by `cmd.cpp`’s higher-level async reclaim command, which handles socket lifetime and reply protocol while this file only validates and dispatches the reclaim request.

Risks: same domain constraints as the usage helper. Callback behavior and async completion semantics are external; this wrapper assumes orchestrator-side lifecycle management is correct.

Study notes: read together with `cmd_reclaim_channel_memory()` in `cmd.cpp`; this file does the domain/channel gatekeeping, while `cmd.cpp` does protocol and deferred completion wiring.
