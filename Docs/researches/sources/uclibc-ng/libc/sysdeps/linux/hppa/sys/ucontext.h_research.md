# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/sys/ucontext.h

## Purpose
Defines public hppa sys/ header ABI content for `ucontext.h`, exposing kernel-facing register, context, or process structures to libc users. The source is 67 lines / 1889 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `greg_t`, `mcontext_t`, `gregset`, `fpregset`, `sigcontext`, `ucontext`.
- Important macros/constants: `_SYS_UCONTEXT_H = 1`, `NGREG = 80`, `NFPREG = 32`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<features.h>`, `<signal.h>`, `<bits/sigcontext.h>`.
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Installed as an architecture-specific public sys/ header for applications and libc internals that need kernel-visible register or context layouts.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
