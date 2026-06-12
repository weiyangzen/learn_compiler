# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_read.c

## Purpose
Implements libc `read` using UHI file-read support.

## Important APIs/Data Structures
Exports `read(int fd, void *buffer, size_t len)`. Uses operation `__MIPS_UHI_READ`, `$4` for fd, `$5` for buffer, `$6` for length, `$25` for operation, `$2` for byte count, and `$3` for errno.

## Control Flow
The wrapper issues the UHI syscall and sets `errno` when return is `-1`.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides the read syscall backend for newlib stdio and POSIX-style I/O under UHI.

## Risks
`size_t` length is passed through `int32_t`, so very large reads can truncate. Blocking and EOF behavior are host-defined.

## Test/Build Signals
Read from files and standard input, verify EOF returns `0`, and invalid descriptors set `errno`.
