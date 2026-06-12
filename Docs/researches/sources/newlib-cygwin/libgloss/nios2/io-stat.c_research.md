# Research: sources/newlib-cygwin/libgloss/nios2/io-stat.c

## Purpose
Implements semihosted `stat` for Nios II path metadata queries.

## Important APIs/Data Structures
Exports `int stat(const char *restrict filename, struct stat *restrict buf)`. Uses temporary `struct gdb_stat` and `__hosted_from_gdb_stat`.

## Control Flow
Hosted flow passes the filename pointer, filename length, and address of the GDB-format stat buffer, invokes `HOSTED_STAT`, converts the GDB buffer into the caller's `struct stat`, maps errno, and returns status. Unhosted flow returns `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled. It also depends on `<sys/stat.h>` and `<string.h>`.

## Integration Points
Supports newlib and application metadata calls against host-visible files through GDB File-I/O.

## Risks
The conversion runs regardless of semihosted failure status. Native `struct stat` layout assumptions must stay aligned with newlib for this target.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
