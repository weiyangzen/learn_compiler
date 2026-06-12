# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_write.c

## Purpose
Implements libc `write` through UHI file-write support.

## Important APIs/Data Structures
Exports `write(int fd, const void *buf, size_t count)`. Uses operation `__MIPS_UHI_WRITE`, `$4` for fd, `$5` for buffer, `$6` for count, `$25` for operation, `$2` for byte count, and `$3` for errno.

## Control Flow
The function issues a UHI syscall, sets `errno` if return is `-1`, and returns the byte count or failure.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Backs newlib stdout/stderr and file writes in the UHI environment.

## Risks
`size_t` count is narrowed to `int32_t`. Partial writes and blocking behavior depend on the host implementation.

## Test/Build Signals
Write to stdout, stderr, and an opened file; verify byte counts, partial/error behavior, and errno on invalid descriptors.
