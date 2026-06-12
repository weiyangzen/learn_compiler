# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_close.c

## Purpose
Implements `close` for the YAMON-backed UHI compatibility layer.

## Important APIs/Data Structures
Exports `close(int32_t fd)`. Uses UHI-style operation constants and YAMON conventions, with `$4` for descriptor and `$2/$3` for return and errno.

## Control Flow
The function issues the monitor syscall sequence, sets `errno` from `$3` on failure, and returns the monitor result.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides file-close support for binaries using YAMON monitor services rather than generic UHI host services.

## Risks
YAMON descriptor semantics may differ from UHI or POSIX. Error translation depends on the monitor returning errno-compatible values.

## Test/Build Signals
Run close on descriptors opened/read through the YAMON path and validate errno on invalid descriptors.
