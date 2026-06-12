# Research: sources/newlib-cygwin/libgloss/nios2/io-read.c

## Purpose
Implements semihosted `read` for Nios II file descriptors.

## Important APIs/Data Structures
Exports `ssize_t read(int fd, void *buf, size_t count)`. Uses parameter words for fd, buffer pointer, and byte count with `HOSTED_READ`.

## Control Flow
Hosted flow fills the parameter buffer, traps to the host, maps errno from word 1, and returns the byte count/status from word 0. Unhosted flow returns `-1` with `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled.

## Integration Points
Works with descriptors opened through hosted `open` and with standard descriptors supplied by the debug agent.

## Risks
Pointer and size are narrowed to 32-bit parameter words. There is no local validation of `buf` or `count`; the host/debug agent controls error reporting.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
