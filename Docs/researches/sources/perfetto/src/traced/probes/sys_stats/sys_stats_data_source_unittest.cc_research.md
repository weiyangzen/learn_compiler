# Research: sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source_unittest.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source_unittest.cc`
Large test suite validating selective meminfo/vmstat parsing, buddyinfo, devfreq, stat CPU/IRQ/softirq/fork counters, cpufreq, diskstats, PSI, thermal zones, CPU idle states, GPU frequency backends, slabinfo, and large-period handling. It uses a mock subclass, fake proc contents via temp files and overrides, `TraceWriterForTesting`, and generated protobufs for assertions. Integration role is strong behavioral documentation for this sampler; study note: tests emphasize parsing correctness and scheduling robustness, especially around huge polling periods and alternate GPU/sysfs layouts.
