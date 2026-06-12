# Research: sources/valgrind/include/vki/vki-amd64-linux.h

## Purpose

This header defines AMD64 Linux kernel-interface constants and structures for Valgrind. It mirrors Linux UAPI pieces needed by syscall wrappers, signal handling, memory mapping, file control, sockets, stat/statfs, terminal ioctls, ptrace, ELF core generation, IPC, and LDT/thread-area handling.

## Important APIs and Data Structures

- Scalar aliases include `__vki_u8`, `__vki_s16`, `__vki_u16`, `__vki_s32`, `__vki_u32`, `__vki_s64`, `__vki_u64`, `vki_u16`, and `vki_u32`.
- Signal ABI definitions include `_VKI_NSIG`, `vki_sigset_t`, signal numbers, `VKI_SA_*`, `vki_sigaction_base`, and `vki_stack_t`.
- Register and context structures include `_vki_fpstate`, `vki_sigcontext`, `vki_user_i387_struct`, `vki_user_regs_struct`, `vki_ucontext`, and ELF register typedefs.
- Syscall-facing constants cover `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_F_*`, `VKI_RLIMIT_*`, socket options, sockios, tty ioctls, poll, ptrace, and errno values.
- Filesystem and IPC structures include `vki_stat`, `vki_statfs`, `vki_statfs64`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_shmid64_ds`, and `vki_shminfo64`.
- `vki_user_desc`/`vki_modify_ldt_t` models the `modify_ldt` syscall structure with the AMD64-specific `lm` bit.

## Control Flow

The header provides compile-time ABI definitions rather than executable logic. Consumers include it for AMD64 Linux builds and then use the constants to decode syscall arguments or construct kernel-compatible structures. The ioctl macros encode and decode ioctl numbers by shifting direction, type, number, and size fields. ELF register set sizing is computed from `vki_user_regs_struct`, binding core-dump note generation to the declared register layout.

## Dependencies

This file assumes common Valgrind kernel-interface typedefs are already available for names such as `__user`, `vki_size_t`, `__vki_kernel_pid_t`, `__vki_kernel_fsid_t`, `__vki_kernel_time_t`, and UID/GID/mode/key aliases. It does not include a machine-types header itself in the visible content, so it depends on the surrounding `vki` include order.

## Integration Points

The definitions are consumed by Valgrind's AMD64 Linux syscall wrappers, memory manager, signal frame construction, ptrace emulation, file/socket/tty ioctl handling, IPC syscall decoding, and core-file output. `VKI_ARCH_SET_FS` and related arch-prctl constants are key integration points for thread-local storage on AMD64. The LDT structure is explicitly documented as needing translation to Valgrind's internal LDT representation.

## Risks

- Constants are copied from specific Linux versions plus later additions; unsupported kernel changes can make values incomplete or stale.
- Struct padding and field widths are ABI-critical; small changes can corrupt syscall argument decoding or guest-visible results.
- `vki_user_desc` is intentionally not the same as Valgrind's internal LDT entry, so using it directly as an internal descriptor would be wrong.
- `VKI_MAP_FIXED_NOREPLACE` and newer ioctl constants depend on kernel support; wrappers need to handle older kernels gracefully.
- The AMD64 signal action includes `sa_restorer`, which must be handled correctly for signal return paths.

## Test and Build Signals

Build tests should compile AMD64 Linux configurations and catch missing common typedefs. ABI tests should compare sizes and offsets for signal, stat, statfs, ptrace, ucontext, and IPC structures against Linux UAPI headers. Runtime signals include passing tests for signal delivery, altstack, arch-prctl FS/GS operations, mmap/open/fcntl flag decoding, tty ioctl decoding, IPC syscalls, ptrace register access, and generated core register notes.
