# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/kernel_stat.h

## Purpose

`bits/kernel_stat.h` records the x86_64 kernel-facing `stat` layout used by low-level file status syscalls.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_STAT_STRUCT_H`, `kernel_stat64`, `types or tagged layouts stat`, `kernel_stat`, `timespec`, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the kernel `stat` structure layout and version selectors visible to libc internals or applications; notable gates are `_BITS_STAT_STRUCT_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Padding, time field, and inode-size mismatches are ABI-visible and can corrupt file metadata returned by syscalls.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
