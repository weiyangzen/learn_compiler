# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_pread.c

## Purpose
Implements `pread` through UHI, reading from a file descriptor at an explicit offset.

## Important APIs/Data Structures
Exports `pread(int fd, void *buf, size_t count, off_t offset)`. Uses operation `__MIPS_UHI_PREAD` and argument registers `$4` through `$7`.

## Control Flow
The wrapper passes fd, buffer, count, and offset to UHI, then sets `errno` if the return value is `-1`.

## Dependencies
Includes `<sys/types.h>`, `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Provides positioned-read support for newlib or application code under UHI.

## Risks
`size_t` and `off_t` are assigned to `int32_t` register variables, so large counts or offsets may truncate on wider ABIs. Buffer memory must be accessible to the host bridge.

## Test/Build Signals
Read from known offsets, beyond EOF, and invalid descriptors; verify data, byte count, and errno. Include large-offset tests where ABI permits.
