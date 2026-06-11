# Research: sources/perfetto/ui/src/plugins/dev.perfetto.StandardGroups/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.StandardGroups/index.ts`
- Purpose: central registry for reusable top-level track groups such as CPU, GPU, IO, SYSTEM, etc.
- Important symbols: `StandardGroup` union type; `groups` map of prebuilt `TrackNode`s; `getOrCreateStandardGroup(workspace, group)`.
- Dependencies: `TrackNode`, `Workspace`.
- Integration role: other plugins depend on this to place tracks under consistent workspace headings.
- Risks: `TrackNode` instances are cached on the plugin instance, so reuse assumes one workspace lifecycle per trace/plugin instance.
