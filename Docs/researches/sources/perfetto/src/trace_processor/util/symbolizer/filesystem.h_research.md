# Research: sources/perfetto/src/trace_processor/util/symbolizer/filesystem.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem.h`
Purpose: abstraction for recursive directory walking across POSIX and Windows.

Important symbols/configuration: `FileCallback` receives `(const char* path, size_t size)`. `WalkDirectories` accepts a vector of roots and returns `bool`.

Dependencies/integration: used by local binary indexing to scan symbol directories.

Risks/study notes: callback contract is size-based and path-string-based only; no error details beyond success/failure bool.
