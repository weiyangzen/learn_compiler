# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/sys/ucontext.h

## Purpose
Defines or implements user context save/restore support, including machine register layouts, stack handoff, signal mask state, and makecontext/setcontext control transfer. The `ucontext_t` layout is public ABI. Padding and reserved fields are intentional compatibility space, especially for signal mask and future ISA state expansion.

## Important APIs/Data Structures
Detected preprocessor definitions: `_SYS_UCONTEXT_H`, `NGREG`, `REG_PC`, `REG_RA`, `REG_SP`, `REG_TP`, `REG_S0`, `REG_S1`, `REG_A0`, `REG_S2`, `REG_NARGS. Direct includes: features.h`, `signal.h`, `bits/sigcontext.h. Named structs/unions/enums: ucontext`, `__riscv_mc_fp_state`, `__riscv_mc_f_ext_state`, `__riscv_mc_d_ext_state`, `__riscv_mc_q_ext_state`, `mcontext_t`.

## Control Flow
Context code saves general and optional floating-point registers into `ucontext_t`/`mcontext_t`, restores them for setcontext/swapcontext, and uses prepared stack/register state for makecontext entry.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, signal and context ABI headers. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Used by public context APIs, signal handling, threading/user schedulers, and any code that inspects or synthesizes machine contexts.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
