# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_unlink.c

## Purpose
Implements libc `unlink` using UHI file deletion support.

## Important APIs/Data Structures
Exports `unlink(const char *file)`. Uses operation `__MIPS_UHI_UNLINK`, `$4` for path, `$25` for operation, `$2` for return, and `$3` for errno.

## Control Flow
The wrapper issues the UHI syscall and sets `errno` on `-1`.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides file removal support for applications linked with the UHI backend.

## Risks
Host filesystem permissions and path translation control behavior. Directory unlink semantics may differ from POSIX expectations.

## Test/Build Signals
Unlink an existing temporary file, retry missing paths, and verify errno values.
