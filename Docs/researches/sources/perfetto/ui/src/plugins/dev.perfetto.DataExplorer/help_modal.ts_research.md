# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/help_modal.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/help_modal.ts`
- Purpose: renders the Data Explorer help modal listing keyboard and interaction shortcuts, including dynamically discovered source-node hotkeys.
- Important symbols: `showHelp`, `getNodeCreationEntries`, `getHelpSections`, `HelpContent`.
- Dependencies: Mithril, shared SCSS, hotkey widgets `HotkeyGlyphs`/`Keycap`, modal system, and `nodeRegistry`.
- Integration role: invoked from `DataExplorer.handleKeyDown` on `?`; it centralizes user-facing documentation for current node-creation bindings and general canvas operations.
- Risks: import/export help says `I`/`E`, which matches current key handling only when no node is selected and focus is on the component; if shortcut rules change elsewhere this modal can drift out of sync. Table rows are built without explicit `<tbody>`.
- Study notes: the dynamic `nodeRegistry.list()` scan means source-node hotkeys shown here reflect runtime registry contents, unlike the hard-coded other sections.
