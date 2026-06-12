# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_read.c

## Purpose
Implements `read` through YAMON monitor services.

## Important APIs/Data Structures
Exports `read(int32_t fd, void *buffer, int32_t len)`. Uses YAMON syscall constants from `yamon_syscalls.h`, including monitor vector indices for character or counted I/O paths.

## Control Flow
The wrapper binds descriptor, buffer, and length to MIPS argument registers, invokes the YAMON service sequence, sets `errno` on failure, and returns the byte count.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `"yamon_syscalls.h"`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides input support when using YAMON instead of generic UHI file I/O.

## Risks
YAMON console/file semantics may be narrower than POSIX. Length is fixed at 32 bits, and blocking behavior depends on the monitor.

## Test/Build Signals
Read from stdin/console and any supported file descriptors under YAMON; verify EOF and invalid descriptor handling.
