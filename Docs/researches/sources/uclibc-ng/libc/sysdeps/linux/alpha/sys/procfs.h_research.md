# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/procfs.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/procfs.h` defines ELF core/procfs register and floating-point set types for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<signal.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/ucontext.h>`, `<sys/user.h>`.
- Defines macros/constants such as `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_NFPREG`, `ELF_PRARGSZ`.
- Declares data records including `elf_siginfo`, `elf_prstatus`, `sigaltstack`, `sigaction`, `timeval`, `elf_prpsinfo`.
- Exposes typedefs such as `elf_greg_t`, `elf_gregset_t`, `elf_fpreg_t`, `elf_fpregset_t`, `psaddr_t`, `prgregset_t`, `prfpregset_t`, `lwpid_t`, `prstatus_t`, `prpsinfo_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_PROCFS_H`, `#if 0`, `#if 0`, `#if 0`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<signal.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/ucontext.h>`, `<sys/user.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates as an architecture-specific public `<sys/...>` header, feeding application builds, ptrace/core-dump tooling, signal context consumers, or compatibility shims that need kernel-visible layouts.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
