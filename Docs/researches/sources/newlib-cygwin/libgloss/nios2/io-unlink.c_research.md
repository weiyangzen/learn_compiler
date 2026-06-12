# Research: sources/newlib-cygwin/libgloss/nios2/io-unlink.c

## Purpose
Implements semihosted `unlink` for deleting host-visible files from Nios II code.

## Important APIs/Data Structures
Exports `int unlink(const char *path)`. Uses `HOSTED_UNLINK`, pathname pointer/length, and errno conversion.

## Control Flow
Hosted flow passes the path pointer and length including terminator, calls `__io_hosted`, maps errno from word 1, and returns word 0. Unhosted flow returns `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled. It also depends on `<stdio.h>` and `<string.h>`.

## Integration Points
Integrates target-side file deletion with GDB File-I/O `Funlink`.

## Risks
No null path guard is present. The operation affects the host/debugger-visible filesystem, not an isolated target filesystem.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
