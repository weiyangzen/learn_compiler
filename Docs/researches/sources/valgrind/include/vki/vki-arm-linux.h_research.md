# Research: sources/valgrind/include/vki/vki-arm-linux.h

## Purpose

This header defines the 32-bit ARM Linux kernel-interface surface for Valgrind. It maps ARM Linux UAPI constants and structures for signals, memory mapping, file control, sockets, stat/statfs, terminal ioctls, register state, ELF notes, ucontext, TLS/LDT compatibility, IPC, ptrace, vm86 compatibility declarations, hardware capabilities, and errno values.

## Important APIs and Data Structures

- Basic aliases mirror Linux integer types, and `VKI_LITTLE_ENDIAN` marks the supported ARM endian mode.
- Page and shared-memory constants include `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MAX_PAGE_SIZE`, and ARM's `VKI_SHMLBA`.
- Signal structures include `vki_old_sigaction`, `vki_sigaction_base`, `vki_sigset_t`, `vki_stack_t`, and `vki_sigcontext`.
- File and memory constants include `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_F_*`, `VKI_RLIMIT_*`, socket constants, sockios, tty ioctls, and poll.
- File metadata structures include 32-bit `vki_stat`, expanded `vki_stat64`, and `vki_statfs`.
- Register structures include `vki_user_fp`, `vki_user_vfp`, `vki_iwmmxt_struct`, `vki_crunch_state`, and `vki_user_regs_struct` with ARM register aliases such as `ARM_r0`, `ARM_sp`, `ARM_pc`, and `ARM_cpsr`.
- IPC and legacy compatibility structures include `vki_ipc64_perm`, semaphore/message/shared-memory descriptors, `vki_ipc_kludge`, `vki_user_desc`, and vm86 structs.

## Control Flow

There is no runtime control flow in the header. Platform-specific Valgrind code includes it to interpret ARM Linux syscall arguments and guest-visible kernel structures. The ioctl macros construct and decode ioctl request numbers. Register aliases map named ARM registers onto the `uregs` array, allowing consumers to access register state symbolically while preserving kernel layout. IPC constants describe the old multiplexed IPC syscall operation numbers.

## Dependencies

The header depends on the surrounding Valgrind `vki` environment for `__user`, `vki_size_t`, `__vki_kernel_pid_t`, `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, `__vki_kernel_mode_t`, `__vki_kernel_time_t`, `__vki_kernel_fsid_t`, and related scalar aliases. `_VKI_IOC_TYPECHECK` is used by ioctl-construction macros and must be defined by common `vki` headers.

## Integration Points

Consumers include ARM Linux syscall wrappers, signal-frame construction and restoration, file/socket/tty ioctl decoders, stat/stat64 handlers, ptrace register handlers, ELF core note generation, VFP/IWMMXT/Crunch register support, shared-memory alignment logic, and hardware-capability handling such as `VKI_HWCAP_NEON`. The `vki_modify_ldt_t` compatibility structure is present because Valgrind shares some x86-oriented abstractions even though ARM does not use x86 segmentation.

## Risks

- Comments warn that some inherited i386 references may be suspect; each value must be treated as an ARM ABI claim, not as generic Linux truth.
- 32-bit structure padding is fragile, especially `vki_stat64`, IPC descriptors, and signal/ucontext layouts.
- Register alias macros rely on exact `uregs` indexing; an index error would break signal, ptrace, and core dump behavior.
- Legacy or architecture-mismatched declarations such as vm86 and LDT structures may be compile-time compatibility shims rather than active ARM kernel features.
- Multiple ptrace register families increase the chance of incomplete save/restore coverage.

## Test and Build Signals

Build checks should compile ARM Linux targets with all common `vki` prerequisites. ABI tests should compare signal, ucontext, stat/stat64, statfs, IPC, and register structures against ARM Linux UAPI headers. Runtime coverage should include signal delivery/return, old and new sigaction paths, mmap/fcntl/socket/tty ioctl decoding, stat64 syscalls, ptrace get/set for core, VFP, IWMMXT, and hardware breakpoint registers, IPC multiplexing, and NEON HWCAP reporting.
