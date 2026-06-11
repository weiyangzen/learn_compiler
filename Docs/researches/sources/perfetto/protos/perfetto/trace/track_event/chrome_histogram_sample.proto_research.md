# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_histogram_sample.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_histogram_sample.proto`
Purpose: models individual Chrome UMA histogram samples. Important symbols: internable `HistogramName`, `ChromeHistogramSample` with `name_hash`, inline `name`, sample value, and `name_iid`. Integration role: optional `TrackEvent.chrome_histogram_sample`. Risks/study: only one of `name` or `name_iid` should be used; name hash translation may rely on separate translation tables.
