# Research: sources/perfetto/test/trace_processor/diff_tests/tables/counters_group_by_freq.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/tables/counters_group_by_freq.py`
Purpose: synthetic trace generator for counter aggregation tests. Important symbols are `synth_common.create_trace()`, `add_ftrace_packet`, and three `add_cpufreq` samples that create repeated frequency values over time. Dependency is `synth_common`; output is serialized protobuf bytes written to stdout for downstream diff tests. Integration role: provides deterministic input for grouping counters by sampled frequency duration. Risk: the script assumes the trace builder defines cpufreq semantics and a single initial packet is enough to materialize CPU tracks.
