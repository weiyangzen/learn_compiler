# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_parser.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_parser.cc`
Parses `ProcessStats` records and emits Chrome-specific process metrics into process args and counter tracks. It detects three fields: `is_peak_rss_resettable` stored as a process arg, `chrome_private_footprint_kb`, and `chrome_peak_resident_set_kb`, both converted from KB to bytes and pushed as counters on interned Chrome process-stat tracks. Dependencies are process/event/track trackers, `tracks::kChromeProcessStatsBlueprint`, and protozero low-level field iteration. Risk: parser scans fields manually and assumes `pid` is readable even if absent or malformed; only a small subset of `ProcessStats::Process` is handled here.
