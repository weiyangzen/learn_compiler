# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/syscall.S

## Purpose
Provides a generic variadic syscall entry point that marshals user arguments into the architecture kernel syscall convention and returns through the common error path. This file is a powerpc syscall entry component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `features.h`. Callable symbols or assembly labels: `syscall`.

## Control Flow
The entry shim reorders registers from the public `syscall` calling convention into the kernel convention, issues the trap instruction, and follows the shared success/error return path.

## Dependencies
This file depends on direct includes listed above, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Exports the public `syscall` or internal syscall trampoline used by code that cannot rely on a fixed typed wrapper.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
