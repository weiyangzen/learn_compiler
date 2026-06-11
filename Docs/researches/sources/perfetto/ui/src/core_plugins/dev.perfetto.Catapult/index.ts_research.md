# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Catapult/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Catapult/index.ts`
- Purpose: core plugin that exposes “legacy UI” entry points both globally and per-trace.
- Important symbols/config: `OPEN_LEGACY_COMMAND_ID`; `onActivate()` registers a hidden file picker command and sidebar item; `onTraceLoad()` adds a trace sidebar action gated by `trace.traceInfo.downloadable`.
- Dependencies/integration/risks: delegates format detection/opening to `legacy_trace_viewer`; logs analytics via `app.analytics` / `trace.analytics`. Risk: file-input lifecycle is DOM-driven and popup behavior depends on browser policy.
