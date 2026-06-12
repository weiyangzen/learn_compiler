# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/vfork.S

## Purpose
Implements the architecture-specific `vfork` wrapper as a thin syscall veneer with libc visibility aliases and syscall error handling. This file is a powerpc vfork component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `__NR_vfork. Direct includes: sys/syscall.h. Callable symbols or assembly labels: __vfork. Visibility/alias annotations: __vfork,vfork`, `vfork`.

## Control Flow
The assembly wrapper loads the vfork syscall number, traps to the kernel, returns directly on success, and transfers negative errors to the common syscall error handler.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Provides the exported `vfork` family symbol and shares syscall/errno handling with the rest of the architecture stubs.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
