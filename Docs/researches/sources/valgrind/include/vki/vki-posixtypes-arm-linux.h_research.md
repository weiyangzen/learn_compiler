# Research: sources/valgrind/include/vki/vki-posixtypes-arm-linux.h

## Purpose

`vki-posixtypes-arm-linux.h` defines the ARM Linux kernel POSIX base types that Valgrind uses to construct guest-visible ABI structures. It mirrors 32-bit Linux/i386-style POSIX typedef widths for modes, offsets, process IDs, IPC IDs, UID/GID variants, sizes, times, clocks, addresses, large offsets, and filesystem IDs.

## Important APIs and Data Structures

- Core typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Pointer and offset support is provided by `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID compatibility surfaces include 16-bit `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, `__vki_kernel_old_uid_t`, `__vki_kernel_old_gid_t`, and 32-bit `__vki_kernel_uid32_t` and `__vki_kernel_gid32_t`.
- `__vki_kernel_fsid_t` stores two integer words.

## Control Flow

The header is a guarded typedef block under `__VKI_POSIXTYPES_ARM_LINUX_H`. It has no conditional branches or executable flow; architecture selection happens before inclusion by Valgrind's ARM Linux build path.

## Dependencies

The file has no direct includes and relies only on standard C scalar widths for a 32-bit ARM build. Its comments identify the source as Linux 2.6-era i386 POSIX types, reflecting ARM's reuse of those ABI widths in this VKI snapshot.

## Integration Points

These typedefs feed ARM VKI structure declarations for file metadata, IPC records, signal structures, timers, resource limits, and syscall marshalling. They also separate guest ABI assumptions from the host compiler and libc headers used to build Valgrind.

## Risks

ARM's legacy UID/GID and IPC PID fields are narrower than many newer or 64-bit targets. Replacing them with generic 32-bit values would alter packed structure layouts and compatibility syscall behavior. Large file offsets still require `__vki_kernel_loff_t` even though `__vki_kernel_off_t` is `long`.

## Test and Build Signals

Build signals include clean ARM Linux target compilation and absence of mismatched typedef diagnostics in included VKI structures. Runtime signals include correct stat/stat64 copying, UID/GID compatibility syscall behavior, IPC permission layout handling, and timer/time syscall argument marshalling.
