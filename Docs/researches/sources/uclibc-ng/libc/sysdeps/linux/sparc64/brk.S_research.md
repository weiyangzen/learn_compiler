# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/brk.S

## Purpose
Implements the SPARC64 `__brk` syscall wrapper, maintaining `__curbrk` and mapping kernel failure indications into `ENOMEM`.

## Important APIs/Data Structures
Symbols: `__brk`, `__curbrk`, `__brk -> brk. Key macros/constants: _ERRNO_H=#include <bits`.

## Control Flow
The requested break is passed to the kernel; the returned break is compared with the request, `__curbrk` is updated on exact success, and mismatch paths set `ENOMEM`.

## Dependencies
Includes `sysdep.h`, `bits/errno.h. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
