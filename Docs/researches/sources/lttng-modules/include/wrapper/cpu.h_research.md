# Research: sources/lttng-modules/include/wrapper/cpu.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/cpu.h`
CPU-hotplug read-side locking wrapper. It maps to `cpus_read_lock/unlock()` on newer kernels and `get_online_cpus/put_online_cpus()` on older ones.
This header centralizes one compatibility split and is likely used around CPU iteration or hotplug-sensitive operations. Risk is mostly around matching the correct lock/unlock pair in callers.
