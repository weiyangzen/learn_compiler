# Research: sources/perfetto/ui/src/plugins/com.android.TrustyTeeCpuTimeline/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.TrustyTeeCpuTimeline/index.ts`
Purpose: registers a custom slice track showing CPU scheduling for `trusty-nop*` threads. Key symbols: single `sched`/`thread` query, `SliceTrack.create(...)`, and a blank `detailsPanel` override because rows do not come from the `slice` table. Dependencies/integration: adds one fixed track node to the default workspace. Risks/study notes: the track is registered unconditionally even if the query returns no rows; depth is set from `cpu`, so rendering assumes CPU index is a meaningful row grouping.
