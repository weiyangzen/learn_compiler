# Research: sources/perfetto/src/trace_processor/sqlite/committed_state_manager.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/committed_state_manager.h`
Purpose: shared committed-state store for per-vtab module state, decoupled from any single SQLite connection.

Important symbols/configuration: `CommittedStateManager` is a string-keyed `FlatHashMap` of `std::shared_ptr<void>`, with `Load`, `Store`, and `Erase`.

Dependencies/integration: composed into `ModuleStateManager` so committed module state can be shared across connections/databases.

Risks/study notes: type erasure means callers must manage casting discipline externally; overwrite path erases then inserts, not update-in-place.
