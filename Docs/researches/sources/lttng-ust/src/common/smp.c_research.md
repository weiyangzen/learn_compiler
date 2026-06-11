# Research: sources/lttng-ust/src/common/smp.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/smp.c`
- Purpose: discovers and caches the number/range of possible CPUs, primarily from sysfs with fallbacks.
- Important symbols: `get_possible_cpus_array_len`, `get_possible_cpu_mask_from_sysfs`, `get_max_cpuid_from_mask`, `get_num_possible_cpus_fallback`, and cache updater `update_possible_cpus_array_len_cache`.
- Dependencies/configuration: reads `/sys/devices/system/cpu/*`, uses `sysconf(_SC_NPROCESSORS_CONF)` as fallback, and logs close failures.
- Integration role: ringbuffer channel creation and per-CPU iteration rely on this to size arrays and validate CPU indices for stream/buffer lookup.
- Risks: assumes CPU ids are contiguous up to max id; cache is process-global and never refreshed, so hotplug changes after initialization are not reflected here.
- Study notes: the comments explain why raw `sysconf` is insufficient on Linux, especially with libc and affinity-mask quirks.
