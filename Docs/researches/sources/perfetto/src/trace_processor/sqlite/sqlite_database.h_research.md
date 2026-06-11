# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_database.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_database.h`
- Purpose: lightweight logical handle for a shared in-memory SQLite database, implemented as a stable memdb URI string.
- Important symbols/configuration: `SqliteDatabase`, `shared_filename()`, and `NextDatabaseId()` backed by a relaxed `std::atomic<uint64_t>`.
- Dependencies: `base::Uint64ToHexStringNoPrefix`.
- Integration role: lets multiple `SqliteConnection` instances attach to the same SQLite memdb backing store by opening the same URI.
- Risks: the object itself holds no DB state; callers must ensure its lifetime covers any connection still using its URI. Uniqueness relies on monotonic process-local IDs, not cross-process coordination.
- Study notes: this is intentionally minimal; the actual backing-store lifecycle is delegated to SQLite’s memdb VFS.
