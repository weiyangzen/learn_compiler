# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/sys/ucontext.h

## Purpose
Defines or implements user context save/restore support, including machine register layouts, stack handoff, signal mask state, and makecontext/setcontext control transfer. The `ucontext_t` layout is public ABI. Padding and reserved fields are intentional compatibility space, especially for signal mask and future ISA state expansion.

## Important APIs/Data Structures
Detected preprocessor definitions: `_SYS_UCONTEXT_H`, `NGREG. Direct includes: features.h`, `signal.h`, `bits/sigcontext.h. Named structs/unions/enums: _libc_fpstate`, `_libc_vrstate`, `ucontext`, `but`, `uc_regs_ptr`, `pt_regs`.

## Control Flow
Context code saves general and optional floating-point registers into `ucontext_t`/`mcontext_t`, restores them for setcontext/swapcontext, and uses prepared stack/register state for makecontext entry.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, signal and context ABI headers. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Used by public context APIs, signal handling, threading/user schedulers, and any code that inspects or synthesizes machine contexts.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
