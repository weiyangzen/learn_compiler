# Research: sources/perfetto/include/perfetto/ext/base/cpu_info_features_allowlist.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/cpu_info_features_allowlist.h`
- Defines append-only `kCpuInfoFeatures` string array, currently `mte` and `mte3`, with explicit compatibility warnings not to remove or reorder entries.
- Integration is trace ABI sensitive: both `traced_probes` and `trace_processor` index these features by position. Major risk is compatibility breakage if ordering changes.
