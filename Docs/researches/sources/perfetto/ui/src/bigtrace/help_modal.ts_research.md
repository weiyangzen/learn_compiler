# Research: sources/perfetto/ui/src/bigtrace/help_modal.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/bigtrace/help_modal.ts`
Purpose: show BigTrace-specific help content and enumerate registered command hotkeys. Important symbols: `toggleHelp()`, `BigTraceHelpContent`, `keycap()`, and use of `HotkeyGlyphs`/`Keycap`. Dependencies/integration: pulls SCSS, Mithril, modal widgets, and `BigTraceApp.instance.commands`; command rows are built dynamically from current registrations. Risks/study notes: static text currently duplicates `Ctrl+Enter` rows for query execution and selection execution.
