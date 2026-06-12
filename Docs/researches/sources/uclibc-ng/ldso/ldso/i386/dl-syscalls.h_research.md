# Research: sources/uclibc-ng/ldso/ldso/i386/dl-syscalls.h

## Purpose
Provides i386 dynamic-loader syscall customizations, primarily optional vDSO wrappers for time functions.

## Important APIs/Data Structures
Includes `../dl-vdso-calls.h when __VDSO_SUPPORT__ is enabled outside UCLIBC_LDSO. Defines __x86_vdso_clock_gettime`, `__x86_vdso_gettimeofday`, `ARCH_VDSO_GETTIMEOFDAY`, `and ARCH_VDSO_CLOCK_GETTIME`.

## Control Flow
The wrappers delegate to generic vDSO call helpers, which choose a vDSO implementation when available and otherwise fall back to libc syscall paths.

## Dependencies
Depends on vDSO loader globals/getters, `<sys/time.h>`, clock/time types, and the generic syscall layer for fallback.

## Integration Points
Connects i386 libc time calls to dynamic-loader-discovered vDSO functions.

## Risks
Only enabled under specific preprocessor conditions. If vDSO support is enabled but the loader does not populate function pointers, wrappers must still fall back correctly.

## Test/Build Signals
Build with and without `__VDSO_SUPPORT__`. Runtime tests can set `VDSO_DISABLE` and compare `clock_gettime`/`gettimeofday` behavior with and without vDSO.
