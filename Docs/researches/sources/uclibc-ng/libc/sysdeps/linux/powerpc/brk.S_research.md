# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/brk.S

## Purpose
Implements `brk` and maintains the architecture-local `__curbrk` value while translating the Linux `brk` syscall result into libc success or failure semantics. This file is a powerpc brk component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_ERRNO_H. Direct includes: features.h`, `ppc_asm.h`, `bits/errno.h`, `sys/syscall.h. Callable symbols or assembly labels: __curbrk`, `brk. Visibility/alias annotations: brk`.

## Control Flow
The code sends the requested break to the kernel, compares the returned break against the requested address, updates `__curbrk` on success, and routes failure through errno translation.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Used by allocator and process memory management code through `brk`, `sbrk`, `and the shared __curbrk` state.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
