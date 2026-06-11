# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_bind.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_bind.h`
Purpose: convenience wrappers around `sqlite3_bind_pointer`.

Important symbols/configuration: `bind::Pointer` binds a raw typed pointer with destructor. `bind::UniquePointer` transfers ownership from `std::unique_ptr<T>` into SQLite by releasing it and reconstructing a temporary unique_ptr in the destructor lambda.

Dependencies/integration: utility for statement bindings carrying native pointers.

Risks/study notes: only pointer binding is wrapped here; name string must match retrieval type at use sites.
