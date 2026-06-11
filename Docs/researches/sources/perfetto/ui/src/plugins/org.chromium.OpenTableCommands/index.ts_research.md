# Research: sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/index.ts`
- Purpose: trace-scoped plugin that registers command-palette actions for opening common built-in SQL tables.
- Important symbols: plugin id `org.Chromium.OpenTableCommands`; command ids under `org.chromium.ShowTable.*`; table constants like `SLICE_TABLE`, `THREAD_TABLE`, `PROCESS_TABLE`.
- Dependencies: `Trace.commands.registerCommand`, `extensions.addLegacySqlTableTab`, and shared table definitions.
- Integration role: lightweight command bridge from plugin surface to legacy SQL table tab creation.
- Risk/study note: command set is hard-coded; adding/removing tables requires source edits rather than data-driven registration.
