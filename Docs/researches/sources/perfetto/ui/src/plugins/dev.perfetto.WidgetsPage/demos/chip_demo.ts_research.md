# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/chip_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/chip_demo.ts`
- Purpose: shows `Chip` as a compact tag with intent, icon, compact/rounded styles, disabled state, and removable behavior.
- Important symbols/config: `renderChip()`, `Intent`, `icon`, `compact`, `rounded`, `removable`.
- Dependencies/integration: composes three `Chip` instances inside a horizontal `Stack`.
- Risks/study notes: removal behavior is not wired to persistent state here; this is a render-oriented demo rather than a full state-management example.
