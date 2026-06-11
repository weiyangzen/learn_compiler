# Research: sources/perfetto/src/kernel_utils/kernel_wakelock_errors.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kernel_utils/kernel_wakelock_errors.h`
Purpose: defines bitmask constants representing kernel wakelock data anomalies. It is a tiny ABI-like header of shared numeric flags.

Important symbols: `kKernelWakelockErrorZeroValue = 1`, `kKernelWakelockErrorNonMonotonicValue = 2`, `kKernelWakelockErrorImplausiblyLargeValue = 4`. Integration role: callers can OR these into an error field without requiring code linkage. Study note: values are powers of two, so intended composition is explicit.
