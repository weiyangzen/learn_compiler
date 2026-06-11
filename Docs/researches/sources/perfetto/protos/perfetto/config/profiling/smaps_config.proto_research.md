# Research: sources/perfetto/protos/perfetto/config/profiling/smaps_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/profiling/smaps_config.proto`
Small config message for `/proc/pid/smaps` collection with enum `VmaField`, `vma_fields`, and `unaggregated`. No imports; defaults are documented in comments rather than enforced in schema. It likely feeds a smaps-oriented data source, with main risks around default-field assumptions and the `unaggregated` switch causing much larger trace output.
