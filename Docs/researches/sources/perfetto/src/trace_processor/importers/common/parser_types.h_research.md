# Research: sources/perfetto/src/trace_processor/importers/common/parser_types.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/parser_types.h`
Defines compact transport structs used on sorting/parser hot paths: inline sched payloads, JSON event payload, packet wrappers, ftrace data with optional `raw_ts`, track-event data with up to 8 extra counters, and `LegacyV8CpuProfileEvent`. Important implementation detail is aggressive size control via `alignas(8)` and `static_assert`s; `JsonEvent` also packs many flags into bitfields. Integration role is ABI-like internal data exchange between tokenizers, sorters, and parsers. Risks: sentinel-based fields (`max int64`, zeroed doubles) are subtle, and changing layout/size can regress memory footprint or compatibility with sorter assumptions.
