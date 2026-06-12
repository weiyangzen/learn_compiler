# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sys/procfs.h

## Purpose

`sys/procfs.h` defines x86_64 ELF core-dump and procfs register-set types used by debuggers and core readers.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_PRARGSZ`, `types or tagged layouts elf_greg_t`, `elf_fpregset_t`, `elf_fpxregset_t`, `prgregset_t`, `prfpregset_t`, `lwpid_t`, `prstatus_t`, `prpsinfo_t`, `user_regs_struct`, `user_fpregs_struct`, `user_fpxregs_struct`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`, `sys/time.h`, `sys/types.h`, `sys/user.h`, `bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the ELF general/floating register sets, `prstatus_t`, `prpsinfo_t`, `and signal-info structures visible to libc internals or applications; notable gates are _SYS_PROCFS_H`, `__WORDSIZE == 32`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `features.h`, `sys/time.h`, `sys/types.h`, `sys/user.h`, `bits/wordsize.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Core-file ABI layouts must match kernel and ELF tooling expectations. Register counts, padding, or process-info field drift breaks debuggers and crash analysis.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
