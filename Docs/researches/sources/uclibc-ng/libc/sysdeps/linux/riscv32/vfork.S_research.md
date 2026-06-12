# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/vfork.S

## Purpose
Implements the architecture-specific `vfork` wrapper as a thin syscall veneer with libc visibility aliases and syscall error handling. This file is a riscv32 vfork component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `__ASSEMBLY__. Direct includes: sys/asm.h`, `sysdep.h`, `linux/sched.h`, `asm/signal.h. Callable symbols or assembly labels: __vfork. Visibility/alias annotations: vfork`, `__vfork`, `vfork`.

## Control Flow
The assembly wrapper loads the vfork syscall number, traps to the kernel, returns directly on success, and transfers negative errors to the common syscall error handler.

## Dependencies
This file depends on direct includes listed above, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Provides the exported `vfork` family symbol and shares syscall/errno handling with the rest of the architecture stubs.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
