# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/clone.S

## Purpose
Implements the architecture-specific `clone` wrapper that creates a child execution context, arranges the child stack, invokes the kernel syscall, and runs the child callback. The child path runs on the supplied stack and cannot rely on the parent unwind frame; the assembly deliberately ends or limits CFI before the divergent child path.

## Important APIs/Data Structures
Detected preprocessor definitions: `_ERRNO_H. Direct includes: sys/asm.h`, `sysdep.h`, `bits/errno.h. Callable symbols or assembly labels: clone`, `__thread_start`.

## Control Flow
The wrapper rejects null callback or child stack, aligns and seeds the child stack, saves callback and argument across the syscall, returns normally in the parent, and in the child calls the callback followed by `_exit`.

## Dependencies
This file depends on direct includes listed above, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Integrates with pthread/thread startup expectations, `_exit`, TLS setup arguments, and public `clone` symbol aliasing.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
