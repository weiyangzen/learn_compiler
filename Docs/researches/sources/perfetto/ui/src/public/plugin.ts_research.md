# Research: sources/perfetto/ui/src/public/plugin.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/plugin.ts`
- Purpose: core plugin API, split into constructor/static side and trace-scoped instance side.
- Important symbols: `PerfettoPluginStatic<T>`, `PerfettoPlugin`, `PluginManager`.
- Integration role: defines plugin ids, dependencies, optional `onActivate`, trace-time instantiation contract, and lookup of enabled plugins.
- Risk/study note: constructor signature is part of the public contract, so plugin class shape changes are sensitive.
