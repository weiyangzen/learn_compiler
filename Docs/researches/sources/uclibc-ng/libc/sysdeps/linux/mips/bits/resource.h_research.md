# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/resource.h

## Purpose

This header defines mips ABI structures and constants for `resource.h` public interfaces.

## Important APIs and Data Structures

Macros: `RLIMIT_CPU`, `RLIMIT_FSIZE`, `RLIMIT_DATA`, `RLIMIT_STACK`, `RLIMIT_CORE`, `RLIMIT_RSS`, `RLIMIT_NOFILE`, `RLIMIT_OFILE`, `RLIMIT_AS`, `RLIMIT_NPROC`, `RLIMIT_MEMLOCK`, `RLIMIT_LOCKS`, `RLIMIT_SIGPENDING`, `RLIMIT_MSGQUEUE`, `RLIMIT_NICE`, `RLIMIT_RTPRIO`, `RLIMIT_RTTIME`, `RLIMIT_NLIMITS; additional symbols are present in the file.; typedefs: rlim_t`, `rlim64_t.; structs: rlimit`, `rlimit64`, `rusage`, `timeval`.; function declarations: none declared

## Control Flow

There is no runtime flow. The header exposes structure layouts, ioctl/termios/resource constants, or filesystem-stat records selected by feature macros.

## Dependencies

It depends on Linux UAPI layout for this architecture and uClibc kernel type definitions.

## Integration Points

It integrates public libc APIs backed by `resource.h` with kernel-compatible binary layouts.

## Risks

The risk is ABI layout drift, especially padding and word-size dependent fields. Numeric constants must match kernel expectations exactly.

## Test/Build Signals

Build signals are public header compile tests and structure-size checks. Runtime signals are representative syscalls/ioctls using these structures.
