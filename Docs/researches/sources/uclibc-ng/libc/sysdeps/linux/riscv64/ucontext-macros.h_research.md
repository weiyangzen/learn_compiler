# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/ucontext-macros.h

## Purpose
This file implements or defines the `riscv64 System V context API. It saves`, `restores`, `or constructs ucontext_t machine state so getcontext`, `setcontext`, `swapcontext`, `and makecontext` interoperate with the register ABI.

## Important APIs/Data Structures
- Macros/constants: `_LINUX_RISCV_UCONTEXT_MACROS_H`, `MCONTEXT_FSR`, `SAVE_FP_REG`, `RESTORE_FP_REG`, `RESTORE_FP_REG_CFI`, `SAVE_INT_REG`, `RESTORE_INT_REG`, `RESTORE_INT_REG_CFI`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `sysdep.h`, `sys/asm.h`, `ucontext_i.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
