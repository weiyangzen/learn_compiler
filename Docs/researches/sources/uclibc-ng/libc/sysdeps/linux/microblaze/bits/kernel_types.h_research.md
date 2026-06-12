# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/bits/kernel_types.h

## Purpose

This header maps microblaze kernel scalar typedefs into uClibc's internal view of Linux UAPI types.

## Important APIs and Data Structures

Macros: `_ASM_MICROBLAZE_POSIX_TYPES_H.; typedefs: __kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`, `__kernel_time_t`, `__kernel_suseconds_t`, `__kernel_clock_t`, `__kernel_timer_t`, `__kernel_clockid_t`, `__kernel_daddr_t`; additional symbols are present in the file.; structs: none declared; function declarations: none declared

## Control Flow

There is no runtime flow. The preprocessor selects word-size or feature-dependent typedefs that other libc headers use to describe kernel-facing structures.

## Dependencies

It depends on word-size macros, compiler support for `long long`, and kernel ABI type widths for this architecture.

## Integration Points

It integrates stat, ipc, signal, and syscall-facing headers with the Linux kernel's expected field types.

## Risks

Type width mistakes are ABI-breaking: structure sizes, syscall argument interpretation, and binary compatibility can all change.

## Test/Build Signals

Build signals are structure-size compile tests and successful inclusion by dependent bits headers. Runtime signals are syscalls using stat/ipc/time structures returning sensible data.
