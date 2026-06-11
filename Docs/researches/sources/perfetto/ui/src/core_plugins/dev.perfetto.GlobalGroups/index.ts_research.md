# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.GlobalGroups/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.GlobalGroups/index.ts`
- Purpose: post-trace-load nicety that auto-expands the only top-level default-workspace group when exactly one exists.
- Important symbols/config: listens on `trace.onTraceReady`; checks `trace.defaultWorkspace.children`.
- Dependencies/integration/risks: very small integration with workspace tree state. Risk: behavior is intentionally narrow and only affects the default workspace root.
