# Research: sources/lttng-ust/tests/unit/libcommon/get_cpu_mask_from_sysfs.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/libcommon/get_cpu_mask_from_sysfs.c`
Purpose: CLI wrapper around `get_cpu_mask_from_sysfs()`. Important symbols: buffer sized by `LTTNG_UST_CPUMASK_SIZE`, exit based on return code; deps: `common/smp.h`. Integration role: shell-driven test helper for real or fixture sysfs masks; risk/study note: prints buffer even on failure.
