# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/cache.c

## Purpose
Implements RISC-V instruction-cache flush support through the architecture syscall and runtime lookup path used after generating or modifying executable code. The RISC-V icache flush syscall is architecture-specific and matters for JITs, dynamic trampolines, and code patching after instruction memory changes.

## Important APIs/Data Structures
Detected preprocessor definitions: `__NR_riscv_flush_icache. Direct includes: stdlib.h`, `atomic.h`, `sys/syscall.h. Callable symbols or assembly labels: __riscv_flush_icache_syscall`, `__lookup_riscv_flush_icache`, `__riscv_flush_icache`, `if`.

## Control Flow
The public flush function resolves the syscall helper if needed, passes address range and flags to the kernel RISC-V icache flush syscall, and returns the syscall result to the caller.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Used by RISC-V code generation, dynamic loading, trampolines, or applications that need explicit icache synchronization.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
