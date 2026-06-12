# Research: sources/valgrind/include/vki/vki-posixtypes-amd64-linux.h

## Purpose

`vki-posixtypes-amd64-linux.h` pins the AMD64 Linux kernel POSIX base typedefs used by Valgrind's VKI layer. It provides target ABI widths for kernel mode, offsets, IDs, sizes, times, clocks, pointer-like addresses, 64-bit file offsets, filesystem IDs, and old/new UID/GID forms.

## Important APIs and Data Structures

- Kernel scalar typedefs include `__vki_kernel_mode_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, `__vki_kernel_size_t`, `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, and `__vki_kernel_clock_t`.
- Timer and clock typedefs are `__vki_kernel_timer_t` and `__vki_kernel_clockid_t`.
- Address and large-offset typedefs are `__vki_kernel_caddr_t` and `__vki_kernel_loff_t`.
- `__vki_kernel_fsid_t` is a small struct with `int val[2]`.
- Compatibility ID typedefs include `__vki_kernel_old_uid_t`, `__vki_kernel_old_gid_t`, `__vki_kernel_uid32_t`, and `__vki_kernel_gid32_t`.

## Control Flow

The file has only the `__VKI_POSIXTYPES_AMD64_LINUX_H` include guard and compile-time typedef declarations. There is no runtime behavior; consumers select this header through the AMD64 Linux VKI target path and then build larger ABI structures from these typedefs.

## Dependencies

This header is intentionally self-contained and does not include other files. It depends on the C compiler's AMD64 data model where `long` and `unsigned long` are 64-bit, matching the copied Linux x86_64 POSIX type definitions.

## Integration Points

The typedefs are consumed by broader AMD64 VKI headers and syscall wrappers when declaring structures such as stat records, resource limits, IPC records, signal-related timestamps, and filesystem identifiers. They keep Valgrind independent from host libc typedefs when modeling the guest kernel ABI.

## Risks

Changing any typedef width can silently alter structure layout at the kernel boundary. In particular, `__vki_kernel_off_t`, `__vki_kernel_size_t`, and time-related typedefs must remain 64-bit on AMD64, while old UID/GID compatibility fields intentionally remain 16-bit.

## Test and Build Signals

Useful signals are successful AMD64 Valgrind builds with no duplicate typedef conflicts and ABI checks that cover stat, IPC, and time-bearing structures. Runtime confidence comes from syscall tests that copy offsets, sizes, UID/GID fields, and filesystem IDs across the guest/kernel boundary.
