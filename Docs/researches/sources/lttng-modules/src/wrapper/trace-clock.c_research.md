# Research: sources/lttng-modules/src/wrapper/trace-clock.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/wrapper/trace-clock.c`
Small implementation file for trace-clock wrapper globals.

Important symbols:
Defines/export `per_cpu(lttng_last_timestamp)` when `LTTNG_USE_NMI_SAFE_CLOCK` is enabled.
Emits a compile-time warning when `LTTNG_CLOCK_NMI_SAFE_BROKEN` is set.

Dependencies and integration:
Backs trace-clock wrapper headers/macros used across LTTng.

Risks/study notes:
The key behavior is in preprocessor-controlled configuration, not in executable logic.
