# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/kernel_stat.h

## Purpose

Describes kernel-returned stat structures for Xtensa before libc translates or exposes them.

## Important APIs/Data Structures

Defines `struct kernel_stat` and `struct kernel_stat64` with device, inode, mode, link count, uid/gid, rdev, size, block, and timestamp fields.

## Control Flow

No runtime control flow exists. Syscall wrappers include this layout when copying data returned by the kernel.

## Dependencies

Depends on the Linux Xtensa kernel stat ABI and timestamp type definitions.

## Integration Points

Integrated with stat/fstat/lstat wrappers and generic uClibc stat conversion code.

## Risks

Layout drift is high risk because file metadata fields can be swapped, truncated, or misaligned without compiler errors.

## Test/Build Signals

Signals are stat-family runtime tests comparing mode, size, timestamps, and inode values with kernel expectations.
