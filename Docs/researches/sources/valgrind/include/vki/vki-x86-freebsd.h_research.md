# Research: sources/valgrind/include/vki/vki-x86-freebsd.h

## Purpose
This header supplies x86 FreeBSD kernel-interface definitions for Valgrind. It describes the 32-bit FreeBSD ABI pieces that Valgrind needs for signal frames, user registers, floating-point state, ELF register sets, and VDSO timehands support.

## Important APIs/Data Structures
Key constants include `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MINSIGSTKSZ`, `_VKI_NSIG`, `VKI_AT_SYSINFO`, FPU format values, and FPU ownership values. Important structures include `vki_sigset_t`, `_vki_env87`, `_vki_save87`, `_vki_envxmm`, `_vki_savexmm`, `_vki_fpstate`, `vki_sigcontext`, `vki_user_regs_struct`, `vki_fpreg`, `vki_dbreg`, `vki_mcontext`, `vki_sigaction_base`, `vki_bintime32`, and `vki_vdso_timehands`.

## Control Flow
There is no executable control flow. The file is a collection of ABI declarations copied from or modeled after FreeBSD kernel headers, guarded by `VKI_X86_FREEBSD_H`.

## Dependencies
It depends on common Valgrind kernel-interface integer typedefs such as `vki_uint32_t` and on the wider FreeBSD `vki` include stack for shared syscall constants and common structures. Alignment attributes on floating-point state are part of the ABI contract.

## Integration Points
FreeBSD x86 signal delivery/restoration, ptrace-like register access, ELF core-note handling, and VDSO emulation use these structures. `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` are the syscall-facing sigaction layouts.

## Risks
The highest-risk areas are register ordering in `vki_sigcontext` and `vki_user_regs_struct`, FPU/XMM save-area layout, and signal-set sizing. Any mismatch with the kernel ABI can break signal unwinding, register restoration, or core dump interpretation on 32-bit FreeBSD.

## Test/Build Signals
FreeBSD x86 builds validate include compatibility. Runtime confidence comes from signal tests, floating-point state preservation tests, thread register tests, and any VDSO time-related tests. The file has no direct test target.
