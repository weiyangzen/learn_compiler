# Research: sources/uclibc-ng/libc/sysdeps/linux/common/arch_prctl.c

## Purpose
Conditionally exposes the architecture-specific `arch_prctl` syscall wrapper.

## Important APIs/Data Structures
Exports `arch_prctl(int code, unsigned long addr)` via `_syscall2` when `__NR_arch_prctl` exists.

## Control Flow
No runtime logic; the file compiles to a wrapper only on supported architectures.

## Dependencies
Includes `<sys/syscall.h>`.

## Integration Points
Used by low-level architecture code and applications that manipulate architecture-specific process/thread state, especially x86-64 FS/GS controls.

## Risks
ABI is architecture-specific; wrong argument type or accidental exposure on unsupported targets causes build or runtime failures.

## Test/Build Signals
Build on x86-64-like targets with `__NR_arch_prctl`; runtime validation should be architecture-aware and avoid corrupting thread-local state.

