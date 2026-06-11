# Research: sources/lttng-ust/src/common/compat/errno.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/compat/errno.h`
Purpose: normalize `ENODATA` availability. If the platform lacks `ENODATA`, it aliases it to `ENOMSG`. Integration role is small portability shim for common error handling. Study note: semantic equivalence is pragmatic, not perfect.
