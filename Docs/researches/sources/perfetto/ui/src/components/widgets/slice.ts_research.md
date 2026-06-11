# Research: sources/perfetto/ui/src/components/widgets/slice.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/slice.ts`
- Purpose: renders slice references and registers SQL-id resolution for slice IDs.
- Key symbols: `sliceRef()`, `TrackEventRef`, `sqlIdRegistry['slice']`, async fetch via `getSlice()`.
- Integration: connects generic SQL reference rendering to slice-specific fetching and UI navigation.
- Risks / study notes: like process refs, it converts bigint IDs through `Number`; unknown IDs degrade gracefully to `"Unknown slice ${id}"`.
