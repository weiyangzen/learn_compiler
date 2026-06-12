# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/pread_write.c

## Purpose

This file supplies MIPS pread/pwrite-style syscall wrappers where 64-bit file offsets require architecture-specific argument handling.

## Important APIs and Data Structures

Important APIs include `pread`, `pwrite`, and their 64-bit variants depending on feature macros. The implementation uses uClibc syscall macros and MIPS-specific splitting/alignment of file offsets.

## Control Flow

Each wrapper arranges file descriptor, buffer, byte count, and offset arguments for the kernel syscall, executes it, and returns the byte count or standard `-1/errno` failure through the syscall macro layer.

## Dependencies

It depends on unistd/syscall declarations, large-file feature macros, and MIPS Linux syscall ABI rules for 64-bit offsets.

## Integration Points

It integrates random-access file I/O with generic libc declarations and large-file aliases.

## Risks

The main risk is offset truncation or register misalignment, which can redirect reads/writes to the wrong file position. Alias configuration must avoid duplicate or missing public symbols.

## Test/Build Signals

Build signals are MIPS `CSRC-y` compilation across large-file configurations. Runtime signals include pread/pwrite at nonzero and >32-bit offsets, short I/O, and EBADF/EINVAL failure cases.
