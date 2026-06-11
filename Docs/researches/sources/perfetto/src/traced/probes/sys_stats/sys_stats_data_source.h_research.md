# Research: sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source.h`
Declares the sys-stats probe plus testing hooks for directory and file reads. Important state includes open proc FDs, `read_buf_`, enabled-counter maps, `tick_`/per-source tick divisors, `ns_per_user_hz_`, and error-once booleans for thermal/devfreq/cpuidle logging. Integration role is a periodic multi-source sampler used by `ProbesProducer`; study note: many readers are private/non-virtual, so most tests work by overriding filesystem accessors rather than reader logic.
