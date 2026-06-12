# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_close.c

## Purpose
Implements libc `close` using the UHI file-close operation.

## Important APIs/Data Structures
Exports `close(int fd)`. Uses operation `__MIPS_UHI_CLOSE`, `$4` for file descriptor, `$25` for operation, `$2` for return status, and `$3` for errno.

## Control Flow
The function executes a UHI syscall and, when the return value is nonzero, copies `$3` through a volatile temporary into `errno` before returning the UHI result.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides the close syscall backend for newlib programs linked against the UHI libgloss variant.

## Risks
The errno dance is needed because `errno` may be a function-like macro that clobbers `$3`; removing it would risk wrong errno values. Return semantics assume UHI returns `0` on success.

## Test/Build Signals
Run close on valid and invalid descriptors under UHI and check both return value and `errno`.
