# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/sys/procfs.h

## Purpose
Publishes NDS32 Linux ABI definitions for debugger, procfs, assembly, or register-facing libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_PRARGSZ; typedefs elf_greg_t`, `elf_gregset_t`, `elf_fpregset_t`, `psaddr_t`, `prgregset_t`, `prfpregset_t`, `lwpid_t`, `prstatus_t`, `and 1 more; structures user_regs`, `user_fpregs`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/user.h>`.

## Dependencies
direct includes `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/user.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
