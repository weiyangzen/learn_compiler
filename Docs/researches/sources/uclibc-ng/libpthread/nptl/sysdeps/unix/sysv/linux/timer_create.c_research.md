# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/timer_create.c

## Purpose
Implements POSIX timer support file `timer_create.c`, bridging user `timer_t` objects to kernel timers and SIGEV_THREAD helper behavior where needed.

## Important APIs/Data Structures
Exposes/implements `timer_create`. Key macros/constants include `timer_create`. Important data structures include `struct timer`, kernel timer IDs, `struct sigevent`, `pthread_attr_t`, and the active SIGEV_THREAD timer list.

## Control Flow
The timer files prefer kernel POSIX timer syscalls when available, cache ENOSYS fallback state, wrap kernel IDs in `struct timer`, and for `SIGEV_THREAD` coordinate with a helper thread and active timer list.

## Dependencies
Includes `<errno.h>`, `<pthread.h>`, `<signal.h>`, `<stdlib.h>`, `<string.h>`, `<time.h>`, `<sysdep.h>`, `<bits/kernel-features.h>`, `<internaltypes.h>`, `<pthreadP.h>`, `"kernel-posix-timers.h"`, `"kernel-posix-cpu-timers.h"`, `<nptl/sysdeps/pthread/timer_create.c>`. Defines or overrides `timer_create`. Depends on `kernel-posix-timers.h`, `pthreadP.h`, signal definitions, and optional kernel feature macros.

## Integration Points
Integrates with librt/libpthread timer APIs, the helper thread in `timer_routines.c`, and kernel timer syscalls or compatibility fallbacks.

## Risks
Timer behavior crosses kernel support probing, user-level fallback, signal delivery, helper-thread lifecycle, and time64 selection; races around delete versus helper dispatch are especially sensitive.

## Test/Build Signals
Runtime signals should cover kernel timer syscalls, ENOSYS fallback if supported, SIGEV_SIGNAL, SIGEV_THREAD, timer delete races, overrun/gettime/settime, and time64 builds.
