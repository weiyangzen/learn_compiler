# Research: sources/valgrind/include/vki/vki-posixtypes-x86-linux.h

## Purpose

`vki-posixtypes-x86-linux.h` defines 32-bit x86 Linux kernel POSIX base typedefs for Valgrind. It mirrors i386 POSIX type widths for modes, offsets, process and IPC IDs, UID/GID fields, sizes, times, clocks, address aliases, large offsets, and filesystem IDs.

## Important APIs and Data Structures

- Kernel scalar typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID compatibility includes 16-bit current/old UID and GID typedefs plus 32-bit `__vki_kernel_uid32_t` and `__vki_kernel_gid32_t`.
- `__vki_kernel_fsid_t` is represented as two integer words.

## Control Flow

The header is a static typedef list guarded by `__VKI_POSIXTYPES_X86_LINUX_H`. It has no runtime behavior and no conditional ABI selection.

## Dependencies

The file is standalone and assumes the 32-bit x86 C data model. Its typedefs are copied from Linux i386 POSIX type definitions and are consumed by wider x86 Linux VKI declarations.

## Integration Points

These types underlie x86 VKI declarations for stat and stat64 records, IPC permissions, signal/time structures, resource accounting, filesystem IDs, and UID/GID compatibility syscalls. They keep Valgrind's guest ABI separate from the build host's headers.

## Risks

The 16-bit UID/GID and IPC PID choices are legacy ABI details that differ from many other architectures. Widening them to generic 32-bit types would alter structure layout and compatibility behavior. Large file support still depends on `__vki_kernel_loff_t`.

## Test and Build Signals

Build signals include clean 32-bit x86 target compilation and stable dependent structure sizes. Runtime signals include correct UID/GID compatibility behavior, stat/stat64 marshalling, IPC permission copying, file offset handling, and time syscall results.
