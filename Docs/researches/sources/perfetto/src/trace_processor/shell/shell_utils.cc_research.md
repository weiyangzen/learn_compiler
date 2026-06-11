# Research: sources/perfetto/src/trace_processor/shell/shell_utils.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/shell_utils.cc`
Purpose: utility functions for colored stderr detection, trace health stats printing, and SQLite export of current processor state.

Important symbols/configuration: `StderrSupportsColors` is disabled on Windows/WASM/Chromium builds. `PrintStats` queries the `stats` table for errors/data loss and prints grouped sections through `PrintStatsSection`. `ExportTraceToDatabase` creates/truncates target DB, `ATTACH`es it, copies every table from `perfetto_tables`, rewrites view DDL from `sqlite_master`, and detaches.

Dependencies/integration: used by load path, export subcommand, and interactive `.dump`.

Risks/study notes: export sanitization only checks for `'` in output path/table names; SQL is still built by string concatenation. There is a visible bug at detach: `bool detach_has_more = attach_it.Next();` uses the wrong iterator instead of `detach_it.Next()`.
