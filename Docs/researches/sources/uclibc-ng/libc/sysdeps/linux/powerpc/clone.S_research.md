# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/clone.S

## Purpose
Implements the architecture-specific `clone` wrapper that creates a child execution context, arranges the child stack, invokes the kernel syscall, and runs the child callback. The child path runs on the supplied stack and cannot rely on the parent unwind frame; the assembly deliberately ends or limits CFI before the divergent child path.

## Important APIs/Data Structures
Detected preprocessor definitions: `_ERRNO_H. Direct includes: features.h`, `bits/errno.h`, `sysdep.h. Callable symbols or assembly labels: __clone`, `.Lparent`, `.Lbadargs. Visibility/alias annotations: __clone`, `clone`.

## Control Flow
The wrapper rejects null callback or child stack, aligns and seeds the child stack, saves callback and argument across the syscall, returns normally in the parent, and in the child calls the callback followed by `_exit`.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Integrates with pthread/thread startup expectations, `_exit`, TLS setup arguments, and public `clone` symbol aliasing.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
