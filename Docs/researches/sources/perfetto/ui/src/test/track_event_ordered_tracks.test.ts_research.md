# Research: sources/perfetto/ui/src/test/track_event_ordered_tracks.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/track_event_ordered_tracks.test.ts`
- Purpose: Confirms three track ordering modes are rendered as expected: chronological, explicit, and lexicographic.
- Important symbols/config: Serial suite opening `track_event_ordered.pb`; expands named root groups and captures timeline screenshots.
- Dependencies/integration/risk: Regression target for ordering policy in track-event ingestion/rendering; assertions are visual only, so exact ordering bugs must be inferred from screenshot diffs.
