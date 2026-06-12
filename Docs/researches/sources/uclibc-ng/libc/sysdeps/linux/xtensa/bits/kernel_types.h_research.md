# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/kernel_types.h

## Purpose

Provides Xtensa-specific kernel type aliases used by uClibc headers that mirror Linux ABI types.

## Important APIs/Data Structures

Defines guarded aliases such as kernel device, inode, mode, link, uid/gid, pid, off, time, clock, and size-related types using Xtensa-sized integer types.

## Control Flow

No runtime flow exists; typedefs are selected at compile time.

## Dependencies

Depends on uClibc bits type conventions and Linux Xtensa kernel type sizes.

## Integration Points

Integrated with syscall ABI headers and structures such as stat, ipc, and signal contexts.

## Risks

Incorrect width or signedness can corrupt ABI-visible structures and syscall arguments.

## Test/Build Signals

Signals are compile-time sizeof checks and successful builds of ABI structure headers.
