# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_write.c

## Purpose
Implements `write` through YAMON monitor output services.

## Important APIs/Data Structures
Exports `write(int32_t fd, void *buffer, int32_t count)`. Uses YAMON syscall constants, UHI register conventions, and errno propagation.

## Control Flow
The wrapper passes descriptor, buffer, and byte count to the monitor service, sets `errno` on failure, and returns the number of bytes written or an error.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `"yamon_syscalls.h"`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Backs stdout/stderr or file writes for YAMON-linked programs.

## Risks
YAMON may only support console-style counted output for some descriptors. Count is 32-bit and partial-write semantics are monitor-defined.

## Test/Build Signals
Write to console descriptors and invalid descriptors under YAMON, confirming byte counts and errno behavior.
