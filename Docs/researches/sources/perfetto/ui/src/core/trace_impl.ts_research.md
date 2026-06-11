# Research: sources/perfetto/ui/src/core/trace_impl.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/trace_impl.ts`
- Purpose: concrete trace-scoped façade exposed to plugins and UI, wiring together managers and trace-local cleanup.
- Important symbols/config: fields for `engine`, `timeline`, `search`, `selection`, `tabs`, `tracks`, `workspaces`, `notes`, `flows`, `statusbar`, `minimap`, `initialPage`, `store`, `trash`; proxy getters for commands/sidebar/pages/settings/omnibox/sidePanel.
- Dependencies/integration: central composition root after a trace is loaded. It binds `SelectionManager` side effects, wraps app-scoped registries so trace-scoped registrations are auto-disposed, and exposes trace opening/navigation helpers back to the app.
- Risks/study notes: `trash` is critical for lifecycle hygiene. `getTraceFile()` only works for downloadable sources and throws otherwise. Search manager is initialized against `this.workspaces.currentWorkspace` at construction time; study how workspace switching interacts with search.
