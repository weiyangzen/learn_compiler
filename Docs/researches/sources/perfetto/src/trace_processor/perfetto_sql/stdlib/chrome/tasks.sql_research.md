# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/tasks.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/tasks.sql`
Purpose: large task-classification module for Chrome scheduler tasks, mojo IPC handling, Java-view-related work, navigation tasks, and a unified `chrome_tasks` view.

Important symbols/configuration: helper functions classify ancestors, extract mojo hashes/frame types, map navigation IPC hashes to readable names, format posted-from info, and identify top-level/Java categories. `_chrome_mojo_slices` merges old and new mojo tracing styles. `_chrome_java_views` trims and filters Java slice names, tagging screenshot ancestry. `chrome_scheduler_tasks` exposes scheduler task metadata. `_chrome_tasks` merges non-embedded top-level slices, Java-only slices, mojo-derived renames, Java-view task names, and navigation specializations.

Dependencies: extensive use of `slice`, `thread_track`, `thread`, `process`, `ancestor_slice`, `descendant_slice`, `args`, and various Perfetto SQL functions.

Integration role: foundational Chrome execution-unit normalization; likely reused by higher-level Chrome performance analyses.

Risks/study notes: many heuristics are trace-version-specific and string-based; category matching (`*toplevel*`, `*Java*`) can over/under-include; several TODOs admit type-model cleanup is pending; mojo classification intentionally avoids sync-call false positives but still depends on first descendant top-level slice.
