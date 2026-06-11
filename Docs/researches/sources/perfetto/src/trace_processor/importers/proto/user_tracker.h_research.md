# Research: sources/perfetto/src/trace_processor/importers/proto/user_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/user_tracker.h`
Purpose: declares the lightweight `UserTracker`. It exposes one mutator, `AddOrUpdateUser`, and internally caches `AndroidUserListTable::Id` per Android user ID.

Study note: this is a thin convenience layer over storage rather than a full importer module.
