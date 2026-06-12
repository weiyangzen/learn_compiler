# Research: sources/uclibc-ng/libc/sysdeps/linux/common/adjtimex.c

## Purpose
Implements `adjtimex` by delegating to `clock_adjtime(CLOCK_REALTIME, ...)`.

## Important APIs/Data Structures
Exports hidden `adjtimex(struct timex *)`, weak alias `__adjtimex`, and `ntp_adjtime` when `__UCLIBC_NTP_LEGACY__` is enabled.

## Control Flow
The function contains a single delegation to `clock_adjtime`, making `CLOCK_REALTIME` the fixed clock id.

## Dependencies
Includes `<sys/timex.h>` and `<time.h>`.

## Integration Points
Bridges legacy NTP time adjustment APIs to the newer clock adjustment implementation.

## Risks
Requires `clock_adjtime` availability and correct alias configuration; privileged behavior and errno propagation depend on the delegated function.

## Test/Build Signals
Build with and without NTP legacy; runtime tests can call read-only modes as unprivileged and privileged adjustment tests under controlled environments.

