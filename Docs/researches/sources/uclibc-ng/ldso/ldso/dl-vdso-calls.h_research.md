# Research: sources/uclibc-ng/ldso/ldso/dl-vdso-calls.h

## Purpose
Provides generic libc-call wrappers that invoke dynamic-loader-discovered vDSO time functions when available and fall back to syscall-backed libc functions otherwise.

## Important APIs/Data Structures
Declares weak getters `_get__dl__vdso_clock_gettime`, `_get__dl__vdso_clock_gettime64`, `and uses clock_gettime_func. Defines __generic_vdso_clock_gettime and __generic_vdso_gettimeofday`.

## Control Flow
`__generic_vdso_clock_gettime` queries the weak getter, calls the vDSO function if present, translates negative vDSO error returns into `errno`, and falls back to `__libc_clock_gettime` when unavailable. Time64 builds prefer `__vdso_clock_gettime64` and down-convert into `struct timespec`. `gettimeofday` is implemented through `CLOCK_REALTIME`.

## Dependencies
Depends on `<sys/time.h>`, `<sys/syscall.h>`, `<errno.h>`, `<time.h>`, `optional internal/time64_helpers.h`, `and vDSO pointers populated by dl-vdso.c`.

## Integration Points
Included by architecture syscall headers, such as i386, to implement `ARCH_VDSO_*` macros.

## Risks
`__generic_vdso_gettimeofday` assumes `tv` is non-null. Time64 conversion must fit the target `time_t` representation.

## Test/Build Signals
Build with and without `__UCLIBC_USE_TIME64`. Runtime tests should cover vDSO present, vDSO disabled/missing, and vDSO error return handling.
