# Research: sources/uclibc-ng/include/sched.h

## Purpose

`sched.h` exposes POSIX process scheduling APIs and, on Linux/GNU builds, CPU affinity set macros and affinity syscalls.

## Important APIs and Data Structures

Public APIs include `sched_setparam`, `sched_getparam`, `sched_setscheduler`, `sched_getscheduler`, `sched_yield`, `priority bound queries`, `and sched_rr_get_interval. GNU/Linux-specific definitions expose CPU_* macros`, `dynamic CPU-set allocation helpers`, `sched_setaffinity`, `and sched_getaffinity`.

## Control Flow

There is no inline runtime logic except CPU-set macro expansion. Header flow imports system scheduling constants from `<bits/sched.h>` and gates affinity support on `__USE_GNU && __UCLIBC_LINUX_SPECIFIC__`.

## Dependencies

Dependencies are `<features.h>`, `<bits/types.h>`, `<stddef.h>`, `<time.h>`, `and <bits/sched.h>`.

## Integration Points

It integrates with real-time scheduling code, thread/process schedulers, CPU affinity tools, and internal libc clone declarations under `_LIBC`.

## Risks

Risks include feature macro differences, target kernel support for policies/affinity, and CPU-set size mismatches when callers pass custom set sizes.

## Test and Build Signals

Signals include compile tests for POSIX scheduling APIs, GNU affinity macros, and runtime checks for expected `errno` behavior when permissions are insufficient.
