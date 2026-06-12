# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_plog.c

## Purpose
Implements a small UHI logging helper for diagnostic messages with minimal formatting.

## Important APIs/Data Structures
Exports `__plog(int8_t *fmt, int32_t num)`. Uses operation `__MIPS_UHI_LOG`, `$4` for format string, `$5` for integer argument, `$25` for operation, and `$2/$3` for return and errno.

## Control Flow
The function issues a UHI log syscall and returns the host result, setting `errno` on failure.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/hal.h>`, and `<mips/uhi_syscalls.h>`.

## Integration Points
Declared by `hal.h`; useful in exception or boot code where full stdio is too heavy.

## Risks
Formatting support is intentionally minimal and host-defined. Logging from exception contexts must avoid relying on clobbered registers or unavailable UHI services.

## Test/Build Signals
Call `__plog` with a literal format and integer under a UHI host and verify output and failure errno behavior.
