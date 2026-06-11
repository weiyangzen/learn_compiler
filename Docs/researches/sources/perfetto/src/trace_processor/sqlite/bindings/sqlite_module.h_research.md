# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_module.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_module.h`
Purpose: template contract/factory for SQLite virtual table modules.

Important symbols/configuration: static flags describe module shape (`kType`, `kSupportsWrites`, `kDoesOverloadFunctions`, `kDoesSupportTransactions`). Declares all SQLite vtab callbacks and helper casts for module context, vtab, and cursor. `CreateModule()` builds a `sqlite3_module` with callback pointers conditionally populated from the static flags.

Dependencies/integration: central ABI bridge between C++ module implementations and SQLite’s `sqlite3_module` struct.

Risks/study notes: many methods are declared-not-defined on purpose, so missing required callbacks fail at link time; default static flag values imply create-only, writable, overload-capable modules unless overridden.
