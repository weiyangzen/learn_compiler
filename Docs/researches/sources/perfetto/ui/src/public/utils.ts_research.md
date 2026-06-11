# Research: sources/perfetto/ui/src/public/utils.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/utils.ts`
- Purpose: helper utilities for track naming, common track URIs, and time-span selection fallback.
- Important symbols: `getTrackName`, `getThreadOrProcUri`, `getThreadUriPrefix`, `getTimeSpanOfSelectionOrVisibleWindow`, `maybeMachineLabel`.
- Integration role: common naming and navigation logic shared across plugins/core track builders.
- Risks: `getTrackName` encodes a fairly large precedence tree; changes can subtly alter UI naming across many track types. `getThreadOrProcUri` throws if both ids are absent.
