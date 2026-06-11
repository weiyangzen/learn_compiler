# Research: sources/perfetto/ui/src/plugins/com.android.AndroidAnr/navigate.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/navigate.ts`
- Purpose: shared navigation helpers for finding main-thread tracks and scrolling/selecting ANR-related ranges.
- Key symbols: `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`.
- Dependencies/integration: inspects `trace.currentWorkspace.flatTracks`, track tags `trackIds`, `trace.scrollTo()`, and `trace.selection.selectArea()`.
- Risks/study notes: track lookup assumes relevant track IDs are exposed in tags; zero-duration case uses focus behavior instead of a range viewport.
