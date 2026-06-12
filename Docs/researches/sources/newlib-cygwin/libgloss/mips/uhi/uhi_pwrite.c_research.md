# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_pwrite.c

## Purpose
Implements `pwrite` through UHI, writing to a file descriptor at an explicit offset.

## Important APIs/Data Structures
Exports `pwrite(int fd, const void *buf, size_t count, off_t offset)`. Uses operation `__MIPS_UHI_PWRITE`, argument registers `$4` through `$7`, and `$3` for errno.

## Control Flow
The function binds fd, buffer, count, offset, and operation, issues the trap, sets `errno` on `-1`, and returns the byte count or failure.

## Dependencies
Includes `<sys/types.h>`, `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Used by applications needing positioned writes without changing descriptor offset.

## Risks
Large counts or offsets can truncate through `int32_t` temporaries. Host filesystem semantics define sparse writes and permission errors.

## Test/Build Signals
Write at offset zero and nonzero offsets, verify file contents, and check errno on read-only or invalid descriptors.
