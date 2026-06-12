# Research: sources/uclibc-ng/ldso/ldso/mips/dl-syscalls.h

## Purpose
Provides MIPS-specific syscall-layer additions for vDSO time calls when supported.

## Important APIs and Data Structures
Defines static wrappers `__mips_vdso_clock_gettime` and `__mips_vdso_gettimeofday` under `__VDSO_SUPPORT__` outside `UCLIBC_LDSO`, and maps them through `ARCH_VDSO_CLOCK_GETTIME` and `ARCH_VDSO_GETTIMEOFDAY`.

## Control Flow
When enabled, time-related calls route through the architecture vDSO helper macros instead of always using syscalls. Otherwise the file contributes no active code.

## Dependencies
Depends on `../dl-vdso-calls.h`, `vDSO support macros`, `clockid_t`, `timespec`, `timeval`, and timezone pointer types.

## Integration Points
Connects MIPS libc/loader syscall wrappers to generic vDSO lookup and dispatch support.

## Risks
The conditional excludes `UCLIBC_LDSO`, so assumptions about availability differ between loader and libc builds. Incorrect vDSO symbol use would affect time calls but not core ELF relocation.

## Test and Build Signals
Build with and without `__VDSO_SUPPORT__`. Runtime signals are successful `clock_gettime` and `gettimeofday` paths on MIPS systems exposing the expected vDSO entries.
