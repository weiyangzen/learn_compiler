# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/statfs.h

## Purpose

This header defines mips ABI structures and constants for `statfs.h` public interfaces.

## Important APIs and Data Structures

Macros: `f_fstyp`, `_STATFS_F_NAMELEN`, `_STATFS_F_FRSIZE.; typedefs: none declared; structs: statfs`, `statfs64`.; function declarations: none declared

## Control Flow

There is no runtime flow. The header exposes structure layouts, ioctl/termios/resource constants, or filesystem-stat records selected by feature macros.

## Dependencies

It depends on Linux UAPI layout for this architecture and uClibc kernel type definitions.

## Integration Points

It integrates public libc APIs backed by `statfs.h` with kernel-compatible binary layouts.

## Risks

The risk is ABI layout drift, especially padding and word-size dependent fields. Numeric constants must match kernel expectations exactly.

## Test/Build Signals

Build signals are public header compile tests and structure-size checks. Runtime signals are representative syscalls/ioctls using these structures.
