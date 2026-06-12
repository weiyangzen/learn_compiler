# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/bits/kernel_types.h

## Purpose
This header fixes `sh ABI-visible type widths and structure layouts for kernel-facing libc interfaces. Its constants and structs must match the Linux kernel/user ABI so public headers such as <sys/stat.h>`, `<sys/resource.h>`, `or <termios.h>` expose binary-compatible data.

## Important APIs/Data Structures
- Macros/constants: `__ASM_SH_POSIX_TYPES_H`, `__ASM_SH_POSIX_TYPES_32_H`.
- Typedefs: `__kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`, `__kernel_time_t`, `__kernel_time64_t`, `__kernel_suseconds_t`, `__kernel_clock_t`, `__kernel_daddr_t`, `__kernel_caddr_t`, `__kernel_uid16_t`, `__kernel_gid16_t`, `__kernel_uid32_t`, `__kernel_gid32_t`, `__kernel_old_uid_t`, `__kernel_old_gid_t`, `__kernel_old_dev_t`, `__kernel_long_t`, `__kernel_old_time_t`, `__kernel_ulong_t`, and 2 more.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
