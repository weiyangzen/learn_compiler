# Research: sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.h`
- Purpose: declares the I2C transaction tracker.
- Important symbols: `kMaxI2cAdapters = 256`, `I2cAdapterMessageCount`, `Enter`, `Exit`, `inflight_i2c_ops_`.
- Dependencies: flat hash map, slice/track trackers, storage/context, `Destructible`.
- Integration role: reusable tracker service attached to trace processor context lifetime.
- Risks: comments describe per-adapter/per-thread tracking, but implementation stores a vector per `UniqueTid` and only examines `back()`, so behavior is effectively stack-like rather than keyed lookup.
