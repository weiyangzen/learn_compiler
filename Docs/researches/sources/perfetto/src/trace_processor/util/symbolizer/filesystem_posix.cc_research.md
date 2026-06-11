# Research: sources/perfetto/src/trace_processor/util/symbolizer/filesystem_posix.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem_posix.cc`
Purpose: POSIX implementation of recursive directory walking, with build-flag fallback.

Important symbols/configuration: under `PERFETTO_LOCAL_SYMBOLIZER`, uses `fts_open`/`fts_read` with `FTS_LOGICAL | FTS_NOCHDIR`; invokes callback for regular files (`FTS_F`). MSan unpoisoning is explicitly applied to `FTSENT` structures.

Dependencies/integration: depends on libc `fts`, `stat`, and Perfetto scoped-resource/file utils.

Risks/study notes: unavailable when local symbolizer support is off, in which case it silently returns `false`. Logical traversal follows symlinks, so recursion behavior depends on `fts` cycle handling.
