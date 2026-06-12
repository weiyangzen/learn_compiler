# Research: sources/valgrind/include/vki/vki-posixtypes-nanomips-linux.h

## Purpose

`vki-posixtypes-nanomips-linux.h` provides nanoMIPS Linux POSIX base typedefs for Valgrind's VKI layer. It mirrors the 32-bit MIPS-style POSIX type widths used by nanoMIPS P32-oriented kernel interfaces.

## Important APIs and Data Structures

- Kernel scalar typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID typedefs include 32-bit `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, `__vki_kernel_old_uid_t`, and `__vki_kernel_old_gid_t`.
- `__vki_kernel_fsid_t` contains two `int` words.

## Control Flow

The file is a simple include-guarded typedef block under `__VKI_POSIXTYPES_NANOMIPS_LINUX_H`. It contains no runtime logic or conditional ABI branches.

## Dependencies

The header is self-contained and assumes the nanoMIPS target's 32-bit data model. It is intended to be used with `vki-nanomips-linux.h`, which declares the larger structures and constants that depend on these typedef widths.

## Integration Points

These typedefs support nanoMIPS syscall marshalling, IPC records, stat-like structures, signal/time fields, resource accounting, and filesystem IDs. They provide the basic scalar contract for the nanoMIPS VKI target.

## Risks

nanoMIPS is related to MIPS but not interchangeable with all MIPS32 or MIPS64 definitions. Reusing the wrong POSIX type header can produce subtly wrong structure layouts, especially around file offsets, UID/GID fields, and IPC permissions.

## Test and Build Signals

Build signals include successful nanoMIPS target compilation and stable layout checks for structures that consume these typedefs. Runtime signals include correct file offset handling, UID/GID translation, IPC permission copying, and time-related syscall behavior.
