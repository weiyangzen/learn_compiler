# Research: sources/perfetto/ui/src/types/vitest.d.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/types/vitest.d.ts`
- Purpose: Pulls Vitest globals (`test`, `expect`, `describe`, `vi`, etc.) into TS type resolution.
- Important symbols/config: Triple-slash reference to `vitest/globals`.
- Dependencies/integration/risk: Type-only integration; relies on Vitest config enabling globals.
