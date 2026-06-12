# Research: sources/valgrind/include/vki/vki-posixtypes-s390x-linux.h

## Purpose

`vki-posixtypes-s390x-linux.h` defines the s390x Linux kernel POSIX base types used by Valgrind. It captures s390x-specific choices for offsets, IDs, sizes, times, clocks, device addresses, UID/GID forms, signal sets, old device IDs, and filesystem IDs.

## Important APIs and Data Structures

- Core typedefs include `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_size_t`, `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- s390-specific supporting typedefs include `__vki_kernel_daddr_t`, `__vki_kernel_caddr_t`, `__vki_kernel_ino_t`, `__vki_kernel_mode_t`, `__vki_kernel_nlink_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_ssize_t`, and `__vki_kernel_ptrdiff_t`.
- UID/GID compatibility typedefs include 16-bit forms, current UID/GID aliases, 32-bit aliases, and `__vki_kernel_old_dev_t`.
- `__vki_kernel_sigset_t` is an unsigned long signal-set scalar.
- `__vki_kernel_fsid_t` contains two integer words.

## Control Flow

The header is a guarded declaration block under `__VKI_POSIXTYPES_S390X_LINUX_H`. It has no runtime logic or conditional typedef branches.

## Dependencies

It is self-contained and assumes the s390x 64-bit Linux data model. The broader s390x VKI architecture header supplies the endian, signal, register, and syscall-facing structures that consume these base typedefs.

## Integration Points

The typedefs support s390x VKI declarations for stat records, IPC permissions, signal sets, resource/time structures, filesystem IDs, and device metadata. They are part of Valgrind's guest ABI definition and must not follow host libc typedefs.

## Risks

s390x is big-endian and has distinctive ABI history. The typedefs include both legacy 16-bit UID/GID forms and current aliases; using the wrong one can change copied kernel structures or compatibility syscall behavior. `__vki_kernel_sigset_t` and old device widths are notable s390-specific fields.

## Test and Build Signals

Build signals include successful s390x target compilation and stable dependent structure layouts. Runtime signals include correct big-endian stat/stat64 copying, signal-set handling, IPC permission marshalling, UID/GID compatibility behavior, and time/offset syscall results.
