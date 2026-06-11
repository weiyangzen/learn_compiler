# Research: sources/lttng-modules/include/wrapper/limits.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/limits.h`
Backfill header for various numeric limit macros not always provided by the kernel headers. It defines `SIZE_MAX`, `PHYS_ADDR_MAX`, integer min/max constants, and `SSIZE_MAX`.
This is support infrastructure for portability. Low risk, but these macros are ABI-significant when used in bounds checks.
