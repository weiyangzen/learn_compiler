# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/index.ts`
- Purpose: main command-registration plugin for global app actions and trace-scoped actions, including file open/close, search/navigation, workspace operations, queries, macros, state save/restore, and settings resets.
- Important symbols/config: large set of predefined SQL snippets; `macrosSetting` uses `z.array(macroSchema)` while `legacyMacrosSetting` preserves deprecated dictionary format and migrates into the new array format; `QUICKSAVE_LOCALSTORAGE_KEY` stores serialized UI state.
- Dependencies/integration/risks: integrates with `AppImpl`, `TraceImpl`, omnibox, sidebar, tabs, selection, timeline, flows, workspaces, settings, `QueryPagePlugin`, feature flags, and state serialization helpers. Risks: this is a high-coupling command hub; migration only runs when new macros are empty; quickload trusts stored JSON shape after `parseAppState`; workspace-copy commands clone tracks shallowly according to `TrackNode.clone()` semantics outside this file.
