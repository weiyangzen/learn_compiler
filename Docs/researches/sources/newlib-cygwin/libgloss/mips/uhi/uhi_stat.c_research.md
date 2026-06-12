# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_stat.c

## Purpose
Implements libc `stat` using existing UHI open/fstat/close operations.

## Important APIs/Data Structures
Exports `stat(const char *filename, struct stat *buf)`. Uses `open`, `fstat`, and `close`, plus flags from `<fcntl.h>`.

## Control Flow
The function opens the target path read-only, returns failure if open fails, calls `fstat` on the descriptor, closes the descriptor, and returns the `fstat` result.

## Dependencies
Includes `<stdint.h>`, `<unistd.h>`, `<errno.h>`, `<fcntl.h>`, `<sys/stat.h>`, `<mips/uhi_syscalls.h>`, `<mips/hal.h>`, and `"uhi_stat.h"`.

## Integration Points
Reuses the UHI wrappers for open, fstat, and close rather than introducing a separate UHI stat operation.

## Risks
Opening a file to stat it changes semantics for directories, special files, permission-restricted paths, and symlinks compared with a native `stat`. Close errors are ignored.

## Test/Build Signals
Stat regular files, directories if supported, missing paths, and permission-denied paths; compare with expected open/fstat behavior under the UHI host.
