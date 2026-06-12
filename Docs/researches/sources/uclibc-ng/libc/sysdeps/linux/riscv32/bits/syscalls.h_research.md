# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/bits/syscalls.h

## Purpose
Defines architecture syscall ABI glue: syscall-number mapping, inline or assembly syscall invocation, errno/error detection, and assembler entry helpers. This file is a riscv32 syscall macros component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `ASM_ARGS_0`, `ASM_ARGS_1`, `ASM_ARGS_2`, `ASM_ARGS_3`, `ASM_ARGS_4`, `ASM_ARGS_5`, `ASM_ARGS_6`, `ASM_ARGS_7`, `LOAD_ARGS_0`, `LOAD_ARGS_1`, `LOAD_ARGS_2`, `LOAD_ARGS_3`, `LOAD_ARGS_4`, `LOAD_ARGS_5`, `LOAD_ARGS_6`, `LOAD_ARGS_7`.

## Control Flow
Wrappers load the syscall number, place arguments in ABI registers, trap into the kernel, test for the architecture negative-error range, and either return the raw result or branch to errno handling.

## Dependencies
This file depends on feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by generated syscall wrappers, hand-written assembly stubs, and inline syscall users throughout libc.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
