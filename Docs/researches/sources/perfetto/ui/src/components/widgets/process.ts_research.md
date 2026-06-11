# Research: sources/perfetto/ui/src/components/widgets/process.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/process.ts`
- Purpose: process reference rendering and context-menu helpers, plus registry hookup for SQL-id-based process references.
- Key symbols: `showProcessDetailsMenuItem()`, `processRefMenuItems()`, `renderProcessRef()`, and `sqlIdRegistry['process'] = createSqlIdRefRenderer(...)`.
- Integration: bridges SQL row/process identifiers into popup UI and details tabs via `ProcessDetailsTab`, `getProcessInfo()`, and global SQL ref renderer registry.
- Risks / study notes: registry registration is side-effectful at module load; `asUpid(Number(id))` narrows bigint IDs through `Number`, which is fine only if IDs stay in safe numeric range.
