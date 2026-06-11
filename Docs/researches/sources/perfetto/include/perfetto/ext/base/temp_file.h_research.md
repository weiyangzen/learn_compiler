# Research: sources/perfetto/include/perfetto/ext/base/temp_file.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/temp_file.h`
Purpose: RAII helpers for temporary files and directories. Important symbols: `GetSysTempDir`, `TempFile::{Create, CreateUnlinked, Unlink, ReleaseFD}`, and `TempDir::Create`. Dependencies/integration: uses `ScopedFile` and filesystem-side cleanup in destructors. Risks/study: `CreateUnlinked` changes filesystem visibility semantics while retaining the FD, and move-only ownership prevents accidental double cleanup.
