# Research: sources/valgrind/include/vki/vki-posixtypes-mips32-linux.h

## Purpose

`vki-posixtypes-mips32-linux.h` records the MIPS32 Linux kernel POSIX base type widths used by Valgrind. It defines the scalar and small struct typedefs needed to model 32-bit MIPS kernel ABI structures independently of host headers.

## Important APIs and Data Structures

- Kernel scalar typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, and `__vki_kernel_size_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- UID/GID aliases include 32-bit `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, `__vki_kernel_old_uid_t`, and `__vki_kernel_old_gid_t`.
- `__vki_kernel_fsid_t` contains `int val[2]`.

## Control Flow

The header has no executable logic. The `__VKI_POSIXTYPES_MIPS32_LINUX_H` guard wraps a direct typedef list copied from MIPS Linux UAPI material.

## Dependencies

The file is self-contained and assumes a 32-bit MIPS C data model. It is paired with broader MIPS32 VKI definitions that supply the actual structure layouts using these typedefs.

## Integration Points

These types are used by Valgrind's MIPS32 Linux syscall and structure definitions for stat, IPC, signal, timer, resource, and filesystem-ID handling. The header supports both endian variants indirectly by providing widths rather than byte-order-specific data.

## Risks

MIPS has several ABI families, so this file must not be substituted for MIPS64 or nanoMIPS POSIX types. Incorrect `long`, size, or UID/GID widths would propagate into many copied kernel structures and cause guest/kernel marshalling errors.

## Test and Build Signals

Build signals include successful MIPS32 target compilation and stable sizes for structures that consume these typedefs. Runtime signals include correct stat/stat64 fields, IPC permission records, UID/GID handling, and time/offset syscall behavior on MIPS32 guests.
