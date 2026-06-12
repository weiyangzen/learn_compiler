# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/sys/ucontext.h

## Purpose
Defines public frv sys/ header ABI content for `ucontext.h`, exposing kernel-facing register, context, or process structures to libc users. The source is 451 lines / 10504 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `greg_t`, `freg_t`, `kernel_user_int_regs`, `kernel_user_fpmedia_regs`, `kernel_user_context`, `user_context`, `sigcontext`, `ucontext`.
- Important macros/constants: `_SYS_UCONTEXT_H = 1`, `NGREG = (10+2+64)`, `REG_PSR = REG_PSR`, `REG_ISR = REG_ISR`, `REG_CCR = REG_CCR`, `REG_CCCR = REG_CCCR`, `REG_LR = REG_LR`, `REG_LCR = REG_LCR`, `REG_PC = REG_PC`, `REG___STATUS = REG___STATUS`, `REG_SYSCALLNO = REG_SYSCALLNO`, `REG_ORIG_GR8 = REG_ORIG_GR8`, `REG_GNER0 = REG_GNER0`, `REG_GNER1 = REG_GNER1`, `REG_GR0 = REG_GR0`, `REG_GR1 = REG_GR1`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<features.h>`, `<signal.h>`, `<bits/sigcontext.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Installed as an architecture-specific public sys/ header for applications and libc internals that need kernel-visible register or context layouts.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
