# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_link.c

## Purpose
Implements libc `link` using the UHI link operation.

## Important APIs/Data Structures
Exports `link(const char *oldname, const char *newname)`. Uses operation `__MIPS_UHI_LINK`, `$4` for old path, `$5` for new path, `$25` for operation, `$2` for return, and `$3` for errno.

## Control Flow
The wrapper binds arguments, issues the UHI syscall, sets `errno` when the return is `-1`, and returns the result.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides hard-link syscall support for newlib programs in UHI environments.

## Risks
Host filesystem semantics may not support hard links. Path pointers must be accessible to the UHI host/simulator.

## Test/Build Signals
Run link creation on a UHI host filesystem, then test failure cases such as nonexistent source or existing destination and verify `errno`.
