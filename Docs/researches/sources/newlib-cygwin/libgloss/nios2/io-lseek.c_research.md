# Research: sources/newlib-cygwin/libgloss/nios2/io-lseek.c

## Purpose
Implements `lseek` by packaging a 64-bit offset for the GDB File-I/O semihosting seek request.

## Important APIs/Data Structures
Exports `off_t lseek(int fd, off_t offset, int whence)`. Uses `HOSTED_LSEEK`, `gdb_parambuf_t`, and `__hosted_to_gdb_lseek_flags`.

## Control Flow
Hosted flow splits `offset` into high and low 32-bit words, writes fd and whence encoding, traps through `__io_hosted`, maps errno from parameter word 2, and reconstructs the 64-bit result from words 0 and 1. Unhosted flow returns `-1` with `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled.

## Integration Points
Integrates file positioning for all semihosted file descriptors returned by `io-open.c`.

## Risks
Signed offset handling depends on `off_t` being compatible with the 64-bit split/recombine logic. Failure returns can be reconstructed as an unsigned 64-bit value before conversion back to `off_t`.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
