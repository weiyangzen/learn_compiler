# Research: sources/perfetto/ui/src/components/extensions.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/extensions.ts`
- Purpose: mutable injection point for a small extension API used to break circular dependencies between tracks, tabs, and context actions.
- Important symbols: `ExtensionApi`, exported `extensions` singleton, `configureExtensions()`.
- Dependencies/integration: wires together debug track creation, legacy SQL table tabs, and visualized arg tracks without direct imports at all call sites.
- Risks/study notes: consumers assume `extensions` has been configured before use; there is no defensive fallback if it is still `undefined`.
