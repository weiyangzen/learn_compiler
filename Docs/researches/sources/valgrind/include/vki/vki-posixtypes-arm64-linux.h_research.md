# Research: sources/valgrind/include/vki/vki-posixtypes-arm64-linux.h

## Purpose

`vki-posixtypes-arm64-linux.h` supplies Valgrind's ARM64 Linux kernel POSIX base typedefs. It follows the asm-generic POSIX type model used by 64-bit ARM kernels for modes, offsets, IDs, sizes, times, clocks, address aliases, large file offsets, and filesystem IDs.

## Important APIs and Data Structures

- Scalar kernel typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID compatibility aliases include 32-bit `__vki_kernel_old_uid_t`, `__vki_kernel_old_gid_t`, `__vki_kernel_uid32_t`, and `__vki_kernel_gid32_t`.
- `__vki_kernel_fsid_t` is defined as two `int` words.

## Control Flow

The header is only an include-guarded typedef list under `__VKI_POSIXTYPES_ARM64_LINUX_H`. There are no runtime paths or preprocessor choices beyond the guard.

## Dependencies

It is self-contained and assumes the ARM64 LP64 data model where `long` and `unsigned long` are 64-bit. Its definitions are sourced from Linux asm-generic UAPI POSIX types, so they must remain aligned with the ARM64 kernel ABI rather than the build host.

## Integration Points

The typedefs are used by ARM64 VKI structure declarations and syscall wrappers for file metadata, signal/time structures, IPC permissions, resource accounting, and filesystem IDs. They are part of the low-level contract that lets Valgrind translate guest kernel data without including host Linux headers.

## Risks

The main risk is accidental drift from the LP64 asm-generic ABI, especially for `__vki_kernel_size_t`, time fields, and offset fields. Treating old UID/GID fields as 16-bit, as on older 32-bit ABIs, would be wrong for this header and would corrupt compatible structure layouts.

## Test and Build Signals

Build signals include successful ARM64 target compilation and no structure-size regressions in VKI users. Runtime signals include correct file offset, timestamp, IPC permission, UID/GID, and filesystem ID behavior in syscall tests.
