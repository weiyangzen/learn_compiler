# Research: sources/sysprof/src/libsysprof/sysprof-cpu-usage.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-cpu-usage.c`
- Purpose: instrument that samples per-CPU utilization and frequency, publishing capture counters for each CPU plus a combined usage counter.
- Important symbols/config: reads `/proc/stat` and `/sys/devices/system/cpu/cpu*/cpufreq/*`; defines two counters per CPU (`CPU Percent`, `CPU Frequency`) plus one combined percent; polling interval is 0.2s.
- Dependencies/integration: uses Dex AIO to batch reads, `SysprofCaptureWriter` counter APIs, and Linux proc/sysfs formats.
- Risks/study notes: Linux-specific behavior is assumed; utilization math divides by total tick delta and can misbehave if a delta is zero; frequency sampling silently falls back to `0` when cpufreq files are absent.
