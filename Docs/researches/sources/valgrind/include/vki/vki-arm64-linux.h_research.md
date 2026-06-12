# Research: sources/valgrind/include/vki/vki-arm64-linux.h

## Purpose

This header defines the ARM64 Linux kernel-interface surface for Valgrind. It mirrors Linux UAPI constants and structures for ARM64 page sizing, signals, memory mapping, file control, sockets, stat/statfs, terminal ioctls, ptrace register state, ELF notes, ucontext, IPC, errno values, tty serial ioctls, and hardware capability flags.

## Important APIs and Data Structures

- Basic aliases define Linux integer types and `VKI_LITTLE_ENDIAN`.
- Page size is runtime-configured through external `UWord VKI_PAGE_SHIFT` and `UWord VKI_PAGE_SIZE`, with maximums set for 64 KiB pages.
- Signal definitions include `vki_sigset_t`, signal numbers, `VKI_SA_*`, `vki_sigaction_base`, `vki_stack_t`, and `vki_sigcontext` with a 4096-byte aligned reserved area for FP/SIMD and future state.
- Syscall constants cover `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_F_*`, `VKI_RLIMIT_*`, socket options, sockios, tty ioctls, poll, ptrace, and errno.
- Metadata and IPC structures include `vki_stat`, `vki_statfs`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_shmid64_ds`, and `vki_shminfo64`.
- Register and core structures include `vki_user_pt_regs`, `vki_user_fpsimd_state`, `vki_elf_gregset_t`, `vki_elf_fpregset_t`, and `vki_ucontext`.
- HWCAP constants expose ARM64 CPU features through `VKI_HWCAP_*`.

## Control Flow

The header contributes compile-time declarations only. Consumers use the external page-size variables after startup detection, then decode or construct kernel ABI objects for syscalls and signal paths. The ioctl macros construct and inspect ioctl numbers. `vki_user_regs_struct` is mapped to `vki_user_pt_regs` with a macro to satisfy consumers expecting the older kernel struct name.

## Dependencies

The file depends on common Valgrind `vki` definitions for `UWord`, `__user`, `vki_size_t`, `__vki_kernel_pid_t`, `__vki_kernel_fsid_t`, `__vki_kernel_time_t`, and UID/GID/mode/key scalar aliases. It also depends on `__uint128_t` for FP/SIMD register storage.

## Integration Points

This file is used by ARM64 Linux syscall wrappers, dynamic page-size initialization, signal frame and ucontext handling, ptrace/core register transport, mmap/shared-memory alignment logic, file/socket/tty syscall decoding, IPC wrappers, and CPU feature reporting. `VKI_SHMLBA` deliberately uses `4 * VKI_PAGE_SIZE` to account for sharing with 32-bit processes, which is an important cross-ABI integration point.

## Risks

- ARM64 supports multiple page sizes, so code that treats `VKI_PAGE_SIZE` as a compile-time constant will be wrong.
- `VKI_SA_RESTORER` and `sa_restorer` are retained despite comments that ARM64 should not use them; signal code must handle that carefully.
- The 4096-byte reserved signal-context area is future-facing and must remain aligned and correctly sized.
- Several x86/LDT sections are commented out, and `vki_modify_ldt_t` is a placeholder `char`; consumers must not assume modify-ldt functionality exists.
- HWCAP coverage ends at the listed feature set and can lag newer kernels.

## Test and Build Signals

Build checks should ensure ARM64 Linux targets link the external page-size variables exactly once. ABI tests should compare signal, stat, statfs, ptrace, ucontext, IPC, and FPSIMD structures against Linux UAPI headers for supported kernels. Runtime tests should cover 4 KiB and 64 KiB page configurations, signal delivery/return, mmap and shared-memory alignment, tty ioctl decoding, ptrace register access, core dump notes, IPC syscalls, and HWCAP feature propagation.
