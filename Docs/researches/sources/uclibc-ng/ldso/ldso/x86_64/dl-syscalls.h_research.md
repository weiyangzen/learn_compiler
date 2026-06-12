# Research: sources/uclibc-ng/ldso/ldso/x86_64/dl-syscalls.h

## Purpose
Adds x86_64-specific vDSO syscall fast paths for the dynamic loader. It wraps vDSO lookup calls for `clock_gettime` and `gettimeofday` and exposes architecture macros used by common ldso syscall code.

## Important APIs/Data Structures
Defines include guard `_DL_SYSCALLS_H`, includes `../dl-vdso-calls.h`, defines static helpers `__x86_64_vdso_clock_gettime` and `__x86_64_vdso_gettimeofday`, and maps `ARCH_VDSO_CLOCK_GETTIME` and `ARCH_VDSO_GETTIMEOFDAY` to those helpers.

## Control Flow
Common ldso code calls the architecture macro. The helper invokes `_dl_vdso_vsym` with the expected symbol name and version string and casts the result to the matching function pointer before calling it.

## Dependencies
Depends on vDSO lookup support from `dl-vdso-calls.h`, `clockid_t`, `struct timespec`, `struct timeval`, `__timezone_ptr_t`, and Linux vDSO symbol/version names for x86_64.

## Integration Points
Included by dynamic-loader syscall support for x86_64. It lets early loader code use vDSO time functions when available while retaining common fallback behavior outside this file.

## Risks
The helper casts lookup results directly to function pointers; a wrong symbol version or signature would fail at runtime. vDSO availability varies by kernel, so callers must tolerate lookup failure behavior from the shared vDSO layer.

## Test/Build Signals
Build signal is successful x86_64 ldso compilation with time-related types visible. Runtime signals include loader operation on kernels with and without matching vDSO symbols.
