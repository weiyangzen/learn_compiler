# Research: sources/newlib-cygwin/libgloss/nios2/io-write.c

## Purpose
Implements semihosted `write` for Nios II file descriptors.

## Important APIs/Data Structures
Exports `ssize_t write(int fd, const void *buf, size_t count)`. Uses `HOSTED_WRITE` with fd, buffer pointer, and byte count.

## Control Flow
Hosted flow fills the parameter buffer, invokes `__io_hosted`, maps errno from word 1, and returns word 0. Unhosted flow returns `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled.

## Integration Points
Provides stdout/stderr and file output when the debug agent supports GDB File-I/O.

## Risks
Pointer and count are truncated to 32-bit protocol words. Short writes and host-side errors must be handled by callers.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
