# Research: sources/valgrind/include/vki/vki-posixtypes-ppc32-linux.h

## Purpose

`vki-posixtypes-ppc32-linux.h` captures the PowerPC 32-bit Linux kernel POSIX base typedefs used by Valgrind. It defines the ABI widths for modes, offsets, process and IPC IDs, UID/GID fields, sizes, times, clocks, address aliases, large file offsets, and filesystem IDs.

## Important APIs and Data Structures

- Core typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID compatibility aliases are all unsigned int in this snapshot: `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, `__vki_kernel_old_uid_t`, and `__vki_kernel_old_gid_t`.
- `__vki_kernel_fsid_t` is a two-word integer struct.

## Control Flow

The file is protected by `__VKI_POSIXTYPES_PPC32_LINUX_H` and otherwise contains only typedef declarations. No runtime or conditional control flow is present.

## Dependencies

The header is standalone and assumes the PPC32 C ABI where `long` is 32-bit. Its values are sourced from Linux PowerPC POSIX type definitions and are used by larger PPC32 VKI structures.

## Integration Points

These typedefs feed PPC32 stat, IPC, resource, signal, time, and filesystem data structures. They are part of the target ABI boundary used by Valgrind's syscall wrappers and should not be replaced by host POSIX typedefs.

## Risks

PowerPC's ABI is big-endian in the paired architecture header, and although this file only declares widths, consumers depend on those widths matching the exact PPC32 kernel layout. Mistakes in IPC PID or UID/GID field widths can affect compatibility syscalls and copied permission structures.

## Test and Build Signals

Build signals include clean PPC32 target compilation and no structure-size regressions in VKI users. Runtime signals include correct stat/stat64, UID/GID, IPC permission, file offset, and time syscall behavior.
