# Research: sources/valgrind/include/vki/vki-ppc32-linux.h

## Purpose

`vki-ppc32-linux.h` captures the PowerPC 32-bit Linux kernel ABI for Valgrind. It provides target constants and structures for signals, registers, memory mappings, file flags, sockets, terminal ioctls, polling, ELF register sets, user context, IPC, shared memory, and selected errno values.

## Important APIs and Data Structures

- Architecture constants include `VKI_BIG_ENDIAN`, page size/max page values, `VKI_SHMLBA`, signal numbers and action flags, `VKI_PROT_*`, `VKI_MAP_*`, file-open/fcntl constants, socket constants, and IPC operation numbers.
- Signal structures include `vki_sigset_t`, `vki_old_sigaction`, `vki_sigaction_base`, `vki_sigaltstack`, and `vki_sigcontext`.
- Register and ELF state includes `vki_pt_regs`, `VKI_PT_*` register indexes, `VKI_ELF_NGREG`, `VKI_ELF_NFPREG`, `VKI_ELF_NVRREG`, `vki_elf_gregset_t`, `vki_elf_fpregset_t`, and vector-register typedefs.
- Filesystem and terminal structures include `vki_stat`, `vki_stat64`, `vki_statfs`, `vki_winsize`, `vki_termio`, `vki_termios`, and `vki_pollfd`.
- IPC structures include `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_ipc_kludge`, `vki_shmid64_ds`, and `vki_shminfo64`.

## Control Flow

The include guard `__VKI_PPC32_LINUX_H` controls the only branch at file scope. The file then acts as a compile-time constant and layout provider. Ioctl values are generated through the PowerPC `_VKI_IOC` family, and terminal constants build on those macros where the kernel ABI requires encoded command numbers.

## Dependencies

The header depends on VKI-provided base types and annotations such as `__vki_u64`, `vki_size_t`, `vki_time_t`, `vki_uid_t`, `vki_gid_t`, `vki_loff_t`, `vki_stack_t`, and `__user`. It mirrors old and newer Linux PowerPC UAPI fragments, so the architecture-specific values should remain isolated from host platform headers.

## Integration Points

It integrates with Valgrind's PowerPC syscall layer for signal handling, `mmap` permissions, file and socket flags, terminal ioctl decoding, stat/stat64 structure translation, ptrace register access, ELF core-note register sets, and SysV IPC copying. The `vki_mcontext` and `vki_ucontext` layouts are used around signal-frame and context operations.

## Risks

PowerPC ioctl encoding has 13 size bits and 3 direction bits in this header, so generic ioctl assumptions are risky. Register indexes such as `VKI_PT_NIP`, `VKI_PT_MSR`, and `VKI_PT_RESULT` are used as ABI offsets; incorrect values affect ptrace and signal diagnostics. Vector register layout and alignment are another sensitive area for Altivec-capable guests.

## Test and Build Signals

Build signals include successful PPC32 target compilation and clean type layout references for vector and context structures. Runtime signals include valid signal delivery/return, correct `stat`/`stat64` marshalling, terminal ioctl tests, ptrace register reads using `VKI_PT_*`, and ELF core/register tests that include GPR, FPR, and vector sets.
