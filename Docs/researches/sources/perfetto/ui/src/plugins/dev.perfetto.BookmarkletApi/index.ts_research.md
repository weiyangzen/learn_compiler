# Research: sources/perfetto/ui/src/plugins/dev.perfetto.BookmarkletApi/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.BookmarkletApi/index.ts`
- Purpose: exposes the current `App` or `Trace` context on `window.ctx` for bookmarklet/debugging access.
- Important symbols: global `Window.ctx` declaration; static `bookmarkletPluginCtx`; `onActivate` stores app-level context; `onTraceLoad` swaps `window.ctx` to the current trace and restores app context on trace disposal.
- Dependencies/integration: depends on plugin lifecycle and `trace.trash.defer`.
- Risks: intentionally exposes powerful internal objects globally, so it is a developer/debug plugin rather than something suitable for hardened builds.
- Study notes: minimal, but important for understanding ad hoc external scripting hooks.
