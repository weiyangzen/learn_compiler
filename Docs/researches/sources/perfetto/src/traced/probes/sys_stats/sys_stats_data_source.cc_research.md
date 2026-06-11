# Research: sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/sys_stats/sys_stats_data_source.cc`
Implements the `linux.sys_stats` sampler, opening proc/sysfs sources once, decoding `SysStatsConfig`, deriving a base tick period from multiple requested periods, and emitting one `sys_stats` packet per tick with only the due sub-readers executed. Important symbols: `ValidateAndClampPeriod`, `ReadSysStats`, per-source readers (`ReadMeminfo`, `ReadVmstat`, `ReadStat`, `ReadDevfreq`, `ReadCpufreq`, `ReadBuddyInfo`, `ReadDiskStat`, `ReadPsi`, `ReadThermalZones`, `ReadCpuIdleStates`, `ReadGpuFrequency`, `ReadSlabInfo`), `ReadFile`, and enabled-counter maps for meminfo/vmstat/stat. Dependencies are procfs/sysfs layouts, `CpuFreqInfo`, pbzero sys-stats protos, task scheduling, and compile-time flag `PERFETTO_FLAGS_SYS_STATS_LARGE_READ`; risks/study notes: period compatibility requires integer multiples, failed file reads permanently reset cached FDs, parsing is schema-by-position for several proc files, and shared `read_buf_` means readers are strictly single-threaded.
