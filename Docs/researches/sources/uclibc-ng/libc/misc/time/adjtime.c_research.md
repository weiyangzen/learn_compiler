# Research: sources/uclibc-ng/libc/misc/time/adjtime.c

## Purpose

`adjtime.c` implements `adjtime`, adjusting the system clock gradually and optionally reporting the remaining adjustment.

## Important APIs and Data Structures

Important API is `int adjtime(const struct timeval *itv`, `struct timeval *otv). Important data structures are struct timeval`, `struct timex`, `MAX_SEC`, `MIN_SEC`, `and ADJ_OFFSET_SINGLESHOT`.

## Control Flow

If `itv` is non-null, the function normalizes seconds and microseconds, checks that the offset can be represented in microseconds without overflowing `long`, stores the offset in `tntx.offset`, and sets `tntx.modes` to `ADJ_OFFSET_SINGLESHOT`. If `itv` is null it sets modes to zero to query status. It calls `adjtimex`, returns failure directly, and converts the resulting microsecond offset back into `otv` when requested.

## Dependencies

It depends on `<sys/time.h>`, `<sys/timex.h>`, `<limits.h>`, `<errno.h>`, `adjtimex`, `and __set_errno`.

## Integration Points

This file integrates libc's BSD-compatible `adjtime` API with the Linux `adjtimex` system interface.

## Risks

The overflow bounds depend on `long` width and microsecond arithmetic. Negative offset normalization is manually handled and should be tested carefully. The call requires appropriate system permissions for setting adjustments.

## Test/Build Signals

Build signals are successful compilation with `struct timex` and `ADJ_OFFSET_SINGLESHOT`. Tests should include null query mode, positive and negative offsets, overflow rejection with `EINVAL`, and invalid-permission behavior.
