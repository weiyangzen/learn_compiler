# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/makecontext.c

## Purpose
Defines or implements user context save/restore support, including machine register layouts, stack handoff, signal mask state, and makecontext/setcontext control transfer. The code assumes eight RISC-V argument registers, places overflow arguments on the prepared stack, and starts execution at `__start_context`.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `sysdep.h`, `sys/asm.h`, `sys/ucontext.h`, `stdarg.h`, `assert.h. Callable symbols or assembly labels: __makecontext`, `if. Visibility/alias annotations: __makecontext`, `makecontext`.

## Control Flow
Context code saves general and optional floating-point registers into `ucontext_t`/`mcontext_t`, restores them for setcontext/swapcontext, and uses prepared stack/register state for makecontext entry.

## Dependencies
This file depends on direct includes listed above, signal and context ABI headers. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Used by public context APIs, signal handling, threading/user schedulers, and any code that inspects or synthesizes machine contexts.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
