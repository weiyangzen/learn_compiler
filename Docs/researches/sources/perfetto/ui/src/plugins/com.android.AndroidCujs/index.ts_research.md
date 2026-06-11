# Research: sources/perfetto/ui/src/plugins/com.android.AndroidCujs/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidCujs/index.ts`
- Purpose: plugin/utility set for surfacing Android CUJ jank/latency slices and related blocking calls as debug tracks or query tabs.
- Key symbols: `addJankCUJDebugTrack()`, `addLatencyCUJDebugTrack()`, `generateCujTrackConfig()`, query constants for jank/latency/blocking calls, several registered commands.
- Dependencies/integration: depends on `QueryPagePlugin`, `addDebugSliceTrack`, and specific Perfetto metrics/modules (`android_jank_cuj_init.sql`, `android.critical_blocking_calls`).
- Risks/study notes: `generateCujTrackConfig()` injects CUJ names directly into SQL `IN (...)`; jank setup relies on a precondition query that some code paths must remember to run.
