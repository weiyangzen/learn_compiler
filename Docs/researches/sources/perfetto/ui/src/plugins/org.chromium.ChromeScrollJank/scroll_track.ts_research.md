# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_track.ts`
- Purpose: top-level scroll track over `chrome_scrolls`.
- Important symbols: `createTopLevelScrollTrack(trace, uri)`, SQL that assigns synthetic row-number IDs, retains raw scroll ID as `rawId`, and formats names as `Scroll <id>`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, and `ScrollDetailsPanel`.
- Risks/study notes: skips rows with null `id` to avoid broken details-panel linkage for traces starting mid-scroll. Distinction between synthetic `id` and underlying `rawId` matters.
