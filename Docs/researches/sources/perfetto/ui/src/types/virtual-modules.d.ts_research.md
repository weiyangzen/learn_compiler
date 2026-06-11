# Research: sources/perfetto/ui/src/types/virtual-modules.d.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/types/virtual-modules.d.ts`
- Purpose: Ambient TypeScript declarations for Vite-generated virtual plugin barrel modules.
- Important symbols/config: Declares `virtual:perfetto/all_plugins` and `virtual:perfetto/all_core_plugins` default-exporting `PerfettoPluginStatic<PerfettoPlugin>[]`.
- Dependencies/integration/risk: Pure type-layer integration with Vite plugin generation; note the deliberate lack of top-level imports to preserve ambient-script behavior.
