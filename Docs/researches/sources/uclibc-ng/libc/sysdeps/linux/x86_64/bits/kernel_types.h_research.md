# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/kernel_types.h

## Purpose

`bits/kernel_types.h` maps x86_64 Linux kernel scalar typedefs into uClibc's internal type names.

## Important APIs and Data Structures

Visible declarations include macros `_ASM_X86_64_POSIX_TYPES_H`, `__ARCH_I386_POSIX_TYPES_H`, `_ASM_X86_POSIX_TYPES_32_H`, `_ASM_X86_POSIX_TYPES_64_H`, `types or tagged layouts __kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`, `__kernel_time_t`, `__kernel_suseconds_t`, `__kernel_clock_t`, `__kernel_daddr_t`, `__kernel_caddr_t`, `__kernel_uid16_t`, and 10 more, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the kernel integer, uid/gid, ino, dev, time, and pointer-sized typedefs visible to libc internals or applications; notable gates are `!defined(__ARCH_I386_POSIX_TYPES_H) && \`, `__USE_ALL`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Every typedef here participates in public structures. Wrong signedness or width causes ABI drift that may only appear when crossing the syscall boundary.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
