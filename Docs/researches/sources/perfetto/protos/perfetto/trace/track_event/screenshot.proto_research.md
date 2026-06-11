# Research: sources/perfetto/protos/perfetto/trace/track_event/screenshot.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/screenshot.proto`
Purpose: embeds screenshot/image payloads in TrackEvents. Important symbols: mutually optional `jpg_image`, `pam_image`, `ppm_image`. Integration role: optional `TrackEvent.screenshot`. Risks/study: schema does not enforce exclusivity or format preference, so producers/consumers need convention.
