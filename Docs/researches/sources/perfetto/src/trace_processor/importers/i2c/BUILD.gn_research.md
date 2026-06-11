# Research: sources/perfetto/src/trace_processor/importers/i2c/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/i2c/BUILD.gn`
- Purpose: build target for the I2C tracker.
- Important symbols/configuration: `source_set("full")` with `i2c_tracker.cc/.h`.
- Dependencies: sorter/storage/types/common importer layers.
- Integration role: packages tracker for use by other importers that decode I2C trace events.
- Risks: no tests or companion parser sources are visible in this subset.
