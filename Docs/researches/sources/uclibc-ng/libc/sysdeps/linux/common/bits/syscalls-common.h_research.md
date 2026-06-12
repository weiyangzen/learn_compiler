# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/syscalls-common.h
## Purpose
Implements architecture-independent syscall wrapper macros layered over port-provided `INTERNAL_SYSCALL_NCS`.

## Important APIs/Data Structures
The main APIs are `INLINE_SYSCALL`, `INLINE_SYSCALL_NCS`, `INTERNAL_SYSCALL`, `_syscall0 through _syscall6`, `plus _time64 and _64` variants.
Notable symbols/macros detected in this file:
- `args`
- `_SYSCALLS_COMMON_H`
- `SYS_ify`
- `INTERNAL_SYSCALL_DECL`
- `INTERNAL_SYSCALL_ERROR_P`
- `INTERNAL_SYSCALL_ERRNO`
- `INLINE_SYSCALL`
- `INLINE_SYSCALL_NOERR`
- `INLINE_SYSCALL_NCS`
- `INLINE_SYSCALL_NOERR_NCS`
- `INTERNAL_SYSCALL`
- `C_DECL_ARGS_0`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `errno.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
