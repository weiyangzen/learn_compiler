# Research: sources/perfetto/ui/src/types/vite.d.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/types/vite.d.ts`
- Purpose: Pulls Vite client ambient types into the project so asset imports and `import.meta.*` compile cleanly.
- Important symbols/config: Triple-slash reference to `vite/client`.
- Dependencies/integration/risk: Build/type-only file; comment explains why `tsconfig.types` is avoided to preserve other ambient packages.
