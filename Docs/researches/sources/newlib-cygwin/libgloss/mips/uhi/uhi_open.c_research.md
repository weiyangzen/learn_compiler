# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_open.c

## Purpose
Implements libc `open` using UHI file-open support.

## Important APIs/Data Structures
Exports `open(const char *file_name, int flags, mode_t mode)`. Uses operation `__MIPS_UHI_OPEN`, `$4` for path, `$5` for flags, `$6` for mode, `$25` for operation, `$2` for fd/result, and `$3` for errno.

## Control Flow
The wrapper binds arguments, invokes the UHI trap, sets `errno` when return is `-1`, and returns the file descriptor or failure code.

## Dependencies
Includes `<sys/types.h>`, `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides the file-open primitive used by newlib I/O under UHI.

## Risks
Target flag and mode values must match the UHI host expectations. Path pointer validity and target string encoding matter.

## Test/Build Signals
Open existing and missing files, create files with modes, and verify errno propagation under UHI.
