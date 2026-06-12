# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/sys/procfs.h

## Purpose
Defines public frv sys/ header ABI content for `procfs.h`, exposing kernel-facing register, context, or process structures to libc users. The source is 125 lines / 4381 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `elf_greg_t`, `elf_fpregset_t`, `prgregset_t`, `prfpregset_t`, `lwpid_t`, `prstatus_t`, `prpsinfo_t`, `user_regs_struct`, `user_int_regs`, `user_fpmedia_regs`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo`.
- Important macros/constants: `_SYS_PROCFS_H = 1`, `ELF_NGREG = (sizeof (struct user_int_regs) / sizeof(elf_greg_t))`, `ELF_PRARGSZ = (80)    /* Number of chars for args.  */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/user.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Installed as an architecture-specific public sys/ header for applications and libc internals that need kernel-visible register or context layouts.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
