# Research: sources/valgrind/include/vki/vki-x86-linux.h

## Purpose
This header models the 32-bit x86 Linux kernel ABI for Valgrind. It provides the `vki_` namespace definitions for signals, memory mapping, file control, stat structures, terminal ioctls, polling, user registers, LDT/TLS descriptors, SysV IPC, ptrace, vm86, and selected errno/ioctl values.

## Important APIs/Data Structures
Important constants include endian and page-size definitions, Linux signal numbers and flags, `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_F_*`, resource limits, socket/ioctl values, terminal ioctls, ptrace requests, and vm86 requests. Important structures include `vki_old_sigaction`, `vki_sigaction_base`, `vki_stack_t`, `_vki_fpstate`, `vki_sigcontext`, `vki_stat`, `vki_stat64`, `vki_statfs`, `vki_termio`, `vki_termios`, `vki_pollfd`, `vki_user_i387_struct`, `vki_user_fxsr_struct`, `vki_user_regs_struct`, `vki_ucontext`, `vki_user_desc`, IPC descriptor structures, and vm86 structures.

## Control Flow
There is no runtime logic. The control structure is organizational: definitions are grouped by source Linux kernel header, with compatibility comments where Linux or libc naming conflicts require Valgrind-specific names.

## Dependencies
The header depends on common Valgrind definitions such as `__user`, `vki_size_t`, and common Linux `vki` infrastructure. It is architecture-specific and assumes 32-bit x86 register, FPU, signal, and TLS layouts.

## Integration Points
Linux x86 syscall wrappers depend on these constants and structures for argument sizing and post-call memory effects. Signal code uses `vki_sigcontext`, `vki_ucontext`, sigaction, and stack definitions. Threading and TLS code use `vki_user_desc` and GDT entry constants. Core dump and ptrace paths use the user register and FPU structures.

## Risks
This file is ABI-sensitive. Mistakes in packed layout, signal numbers, ioctl encoding, stat field order, or TLS descriptor fields can cause subtle runtime failures only on 32-bit Linux. The file mixes old kernel-era definitions with newer additions such as `MAP_FIXED_NOREPLACE`, so version coverage needs care.

## Test/Build Signals
Linux x86 compilation is the basic check. Stronger signals include signal delivery tests, syscall wrapper tests for stat/fcntl/mmap/ioctl/poll, TLS and thread tests, ptrace/core-file tests, and vm86-specific tests where available.
