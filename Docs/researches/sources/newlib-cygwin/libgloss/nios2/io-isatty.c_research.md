# Research: sources/newlib-cygwin/libgloss/nios2/io-isatty.c

## Purpose
Implements `isatty` for Nios II hosted semihosting and a permissive unhosted fallback.

## Important APIs/Data Structures
Exports `int isatty(int fd)`. Uses a one-entry `gdb_parambuf_t`, `HOSTED_ISATTY`, and GDB errno conversion.

## Control Flow
Hosted flow writes the file descriptor into parameter word 0, invokes `__io_hosted`, maps returned errno from word 1, and returns word 0. The unhosted path simply returns `1`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled.

## Integration Points
Used by newlib stdio to decide terminal behavior. Hosted mode delegates to GDB File-I/O `Fisatty`; unhosted mode makes all descriptors look terminal-like.

## Risks
The unhosted always-true behavior can mask missing device support. Hosted callers must handle target/host disagreement about descriptor validity.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
