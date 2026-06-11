# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/index.ts`
- Purpose: registers `/flags` and `/plugins` pages plus their sidebar entries.
- Important symbols/config: plugin id `dev.perfetto.FlagsPage`; uses `FlagsPage` and `PluginsPage` renderers.
- Dependencies/integration/risks: small routing/sidebar integration layer around page components; no trace-scoped behavior.
