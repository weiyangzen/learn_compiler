# Research: sources/perfetto/test/configs/traced_perf.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/traced_perf.cfg`
Purpose: perf sampling config combined with process stats. Important config: 10 MB ring buffer, datasource `linux.perf` with `all_cpus` and `sampling_frequency: 10`, plus `linux.process_stats` polling every 100 ms, 60-second duration. Dependencies: traced_perf / perf_event permissions and process stats support. Integration role: baseline perf sampling preset. Risk/study note: system-wide perf availability is kernel/SELinux dependent.
