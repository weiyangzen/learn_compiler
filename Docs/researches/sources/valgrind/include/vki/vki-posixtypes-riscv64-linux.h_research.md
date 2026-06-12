# Research: sources/valgrind/include/vki/vki-posixtypes-riscv64-linux.h

## Purpose

`vki-posixtypes-riscv64-linux.h` provides RISC-V 64-bit Linux kernel POSIX base typedefs for Valgrind. It mirrors Linux asm-generic POSIX types as used by riscv64 for core IDs, sizes, offsets, times, clocks, address aliases, large offsets, UID/GID variants, and filesystem IDs.

## Important APIs and Data Structures

- Core typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID aliases include `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, `__vki_kernel_old_uid_t`, and `__vki_kernel_old_gid_t`.
- `__vki_kernel_fsid_t` is a two-integer structure.

## Control Flow

The header is protected by `__VKI_POSIXTYPES_RISCV64_LINUX_H` and contains only typedef declarations. There are no runtime branches or target feature conditionals.

## Dependencies

The file is self-contained and assumes the riscv64 LP64 ABI. It pairs with the broader RISC-V VKI Linux header, which supplies the architecture-specific structures and constants using these base typedefs.

## Integration Points

These typedefs are used by riscv64 syscall wrappers and VKI structure declarations for stat-like data, IPC permissions, signal/time fields, resource accounting, and filesystem IDs. They also preserve the guest ABI independently from host libc definitions.

## Risks

Because riscv64 mostly follows asm-generic Linux definitions, it is tempting to share typedefs blindly with other generic targets. That is only safe if the target data model and old UID/GID widths remain identical; otherwise structure layouts can drift.

## Test and Build Signals

Build signals include clean riscv64 target compilation and stable sizes for dependent VKI structures. Runtime signals include correct stat/statfs, IPC permission, UID/GID, large-offset, and time syscall behavior.
