# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_lseek.c

## Purpose
Implements libc `lseek` through UHI.

## Important APIs/Data Structures
Exports `lseek(int fd, off_t offset, int whence)`. Uses operation `__MIPS_UHI_LSEEK`, `$4` for fd, `$5` for offset, `$6` for whence, `$25` for operation, `$2` for return, and `$3` for errno.

## Control Flow
The function issues the UHI syscall and sets `errno` if the returned offset is `-1`.

## Dependencies
Includes `<sys/types.h>`, `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Used by stdio and file APIs that reposition file descriptors in the UHI backend.

## Risks
The code passes `off_t` through an `int32_t` register variable, which can truncate offsets when `off_t` is wider than 32 bits. Host and target whence constants must agree.

## Test/Build Signals
Test seeking within files, beyond EOF, and on invalid descriptors across ABIs, especially any ABI where `off_t` is 64-bit.
