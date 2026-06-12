# Research: sources/uclibc-ng/ldso/ldso/aarch64/dl-syscalls.h

## Purpose
Adds AArch64-specific vDSO syscall hook names and wrappers for loader syscall support.

## Important APIs/Data Structures
Defines `__ARCH_VDSO_GETTIMEOFDAY_NAME as __kernel_gettimeofday and __ARCH_VDSO_CLOCK_GETTIME_NAME as __kernel_clock_gettime. When vDSO support is enabled outside UCLIBC_LDSO`, `defines __aarch64_vdso_clock_gettime`, `__aarch64_vdso_gettimeofday`, `and ARCH_VDSO_*` macros.

## Control Flow
The file undefines prior generic vDSO names, sets AArch64 symbol names, conditionally includes generic vDSO call helpers, and wraps them with architecture-named static functions.

## Dependencies
Depends on `../dl-vdso-calls.h` when `__VDSO_SUPPORT__ && !UCLIBC_LDSO`, plus time and timeval types from the including syscall context.

## Integration Points
Included by `dl-syscall.h` for AArch64 so libc-side fast time calls can route through the vDSO.

## Risks
Wrong vDSO symbol names silently disable or misroute fast time functions. The wrappers are intentionally excluded from the runtime loader itself.

## Test/Build Signals
Build with vDSO support enabled and disabled. Runtime tests should compare `clock_gettime` and `gettimeofday` behavior with kernels exposing AArch64 vDSO symbols.
