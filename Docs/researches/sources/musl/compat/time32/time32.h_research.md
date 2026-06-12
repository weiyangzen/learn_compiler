# Research: sources/musl/compat/time32/time32.h

## Purpose
This header centralizes the 32-bit time compatibility ABI: `time32_t`, 32-bit timeval/timespec/itimerspec structures, and symbol-renamed declarations for legacy entry points. The companion C files include it to translate between old 32-bit time interfaces and musl's native time64 implementation.

## Important APIs/Data Structures
- Includes: `sys/types.h`.
- Macros/constants: `TIME32_H`.
- Typedefs: `time32_t`.
- Struct references/definitions: `timeval32`, `itimerval32`, `timespec32`, `itimerspec32`, `tm`.
- Functions or prototypes: `__adjtime32`, `__adjtimex_time32`, `__aio_suspend_time32`, `__clock_adjtime32`, `__clock_getres_time32`, `__clock_gettime32`, `__clock_nanosleep_time32`, `__clock_settime32`, `__cnd_timedwait_time32`, `__difftime32`, `__fstat_time32`, `__fstatat_time32`, `__ftime32`, `__futimens_time32`, `__futimes_time32`, `__futimesat_time32`, `__getitimer_time32`, `__getrusage_time32`; plus 38 more..
- Assembly symbol aliases: `adjtime`, `adjtimex`, `aio_suspend`, `clock_adjtime`, `clock_getres`, `clock_gettime`, `clock_nanosleep`, `clock_settime`, `cnd_timedwait`, `ctime`, `ctime_r`, `difftime`; plus 50 more..

## Control Flow
- Control flow is local and declarative; consumers include or link the definitions into larger musl paths.

## Dependencies
- Direct include dependencies are `sys/types.h`.
- It depends on `time32.h` declarations and native musl time/stat/socket/thread entry points for the actual operation.

## Integration Points
- Linked into compatibility builds so old 32-bit-time symbol names continue to resolve while the rest of libc uses native time64 internals.

## Risks
- Narrowing native time values back to 32-bit fields can overflow near the 2038 boundary or for negative timestamps if range checks are incomplete.
- Wrapper signatures must keep exported symbol names and errno behavior identical to the legacy ABI.

## Additional Notes
- The local scan found 1 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `__adjtime32`, `__adjtimex_time32`, `__aio_suspend_time32`, `__clock_adjtime32`, `__clock_getres_time32`, `__clock_gettime32`, `__clock_nanosleep_time32`, `__clock_settime32`; plus 48 more., which are the main review anchors.
- Structure names referenced here include `timeval32`, `itimerval32`, `timespec32`, `itimerspec32`, `tm`; layout-sensitive consumers should be checked before changing fields.
- Assembly-facing tokens include `adjtime`, `adjtimex`, `aio_suspend`, `clock_adjtime`, `clock_getres`, `clock_gettime`, `clock_nanosleep`, `clock_settime`, `cnd_timedwait`, `ctime`; plus 61 more..

## Test/Build Signals
- Build signal: compile with time32 compatibility enabled and confirm the intended legacy symbol is emitted.
- Runtime signal: exercise the wrapper with representative pre-epoch, current, and boundary timestamps plus null-pointer/error cases matching the underlying API.
