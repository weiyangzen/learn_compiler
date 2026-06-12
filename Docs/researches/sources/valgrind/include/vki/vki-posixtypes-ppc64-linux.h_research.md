# Research: sources/valgrind/include/vki/vki-posixtypes-ppc64-linux.h

## Purpose

`vki-posixtypes-ppc64-linux.h` defines PowerPC 64-bit Linux kernel POSIX base types for Valgrind. It captures the LP64 PPC kernel ABI for inode and link counts, modes, offsets, IDs, sizes, pointer differences, times, device addresses, UID/GID compatibility forms, old device IDs, and filesystem IDs.

## Important APIs and Data Structures

- File and identity typedefs include `__vki_kernel_ino_t`, `__vki_kernel_nlink_t`, `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_loff_t`, `__vki_kernel_pid_t`, and `__vki_kernel_ipc_pid_t`.
- Size and pointer typedefs include `__vki_kernel_size_t`, `__vki_kernel_ssize_t`, and `__vki_kernel_ptrdiff_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Compatibility typedefs include `__vki_kernel_uid16_t`, `__vki_kernel_gid16_t`, `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, old UID/GID aliases, and `__vki_kernel_old_dev_t`.
- `__vki_kernel_fsid_t` contains two `int` words.

## Control Flow

The file is a guarded typedef block under `__VKI_POSIXTYPES_PPC64_LINUX_H`. It has no executable control flow or architecture branches.

## Dependencies

It is self-contained and assumes a PPC64 LP64 data model where `long` and `unsigned long` are 64-bit. The paired PPC64 VKI header handles endian and larger structure concerns using these typedefs.

## Integration Points

The typedefs are used by PPC64 VKI stat, IPC, signal, resource, time, filesystem, and device structure declarations. They help Valgrind preserve the PPC64 guest ABI even when built on a different host.

## Risks

PPC64 supports both big- and little-endian execution, but this file must still provide the same target widths. Accidentally substituting PPC32 typedefs would break inode, link, size, ssize, pointer-difference, and old-device fields across many kernel structures.

## Test and Build Signals

Build signals include successful PPC64 big- and little-endian target builds and stable structure-size checks. Runtime signals include correct stat/statfs, IPC permissions, old device fields, UID/GID compatibility, and time/offset syscall behavior.
