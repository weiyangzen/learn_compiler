# Research: sources/uclibc-ng/libc/sysdeps/linux/common/alarm.c

## Purpose
Implements `alarm`, directly via the kernel syscall when usable or via `setitimer` fallback for time64/no-direct-syscall cases.

## Important APIs/Data Structures
Exports hidden `alarm(unsigned int)`.

## Control Flow
If `__NR_alarm exists and time64 is not active`, `_syscall1 emits the wrapper. Otherwise the fallback builds an ITIMER_REAL one-shot timer`, `calls setitimer`, and rounds the previous remaining microseconds up to the next second.

## Dependencies
Includes `<sys/syscall.h>`, `<unistd.h>`, `and <sys/time.h>` for the fallback.

## Integration Points
Provides POSIX alarm scheduling and shares timer behavior with interval timer APIs.

## Risks
Fallback rounding and time64 interactions must match expected `alarm` semantics; failures return zero and can mask errno-sensitive callers.

## Test/Build Signals
Runtime tests should set, replace, and cancel alarms; time64 builds should verify fallback compilation and remaining-time rounding.

