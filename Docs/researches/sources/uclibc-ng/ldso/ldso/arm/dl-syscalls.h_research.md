# Research: sources/uclibc-ng/ldso/ldso/arm/dl-syscalls.h

## Purpose
Adds ARM-specific optional vDSO syscall wrappers for time functions.

## Important APIs/Data Structures
When `__VDSO_SUPPORT__ is enabled outside UCLIBC_LDSO`, `defines __arm_vdso_clock_gettime`, `__arm_vdso_gettimeofday`, `and maps ARCH_VDSO_CLOCK_GETTIME and ARCH_VDSO_GETTIMEOFDAY` to them.

## Control Flow
The header conditionally includes generic vDSO call support and forwards the ARM wrapper calls to `__generic_vdso_clock_gettime` and `__generic_vdso_gettimeofday`.

## Dependencies
Depends on `../dl-vdso-calls.h` and time/timeval types from the including context.

## Integration Points
Included by common `dl-syscall.h` for ARM builds to provide architecture-specific vDSO glue.

## Risks
The wrapper is excluded from `UCLIBC_LDSO`; accidentally enabling it in the runtime loader could introduce unavailable dependencies during early startup.

## Test/Build Signals
Build ARM with and without vDSO support. Runtime tests should verify time functions on kernels with and without usable vDSO entries.
