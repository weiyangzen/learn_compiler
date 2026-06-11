# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_latency_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_latency_info.proto`
Purpose: typed payload for Chrome input-latency pipeline tracking. Important symbols: `ChromeLatencyInfo.trace_id`, ordered-but-not-tag-ordered `Step` enum, `LatencyComponentType`, repeated `ComponentInfo`, input/coalescing metadata. Integration role: optional `TrackEvent.chrome_latency_info`. Risks/study: comments warn that semantic order is enum declaration order, not field/tag order; multiple ID concepts (`trace_id`, `gesture_scroll_id`, `touch_id`) coexist.
