# Research: sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/thermal_tracker.h`
- Purpose: declares the supported thermal parser entry points.
- Important symbols: four parse methods correspond to standard temperature/cdev plus two Exynos-specific variants.
- Dependencies/integration: depends on descriptors utility for `protozero::ConstBytes`.
- Risks/study notes: timestamp sourcing is not obvious from the header; must inspect implementation for the embedded-timestamp special case.
