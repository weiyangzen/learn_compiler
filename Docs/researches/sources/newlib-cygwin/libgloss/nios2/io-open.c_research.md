# Research: sources/newlib-cygwin/libgloss/nios2/io-open.c

## Purpose
Implements semihosted `open` for Nios II.

## Important APIs/Data Structures
Exports variadic `int open(const char *fname, int flags, ...)`. Uses `strlen`, `va_arg(mode_t)`, `__hosted_to_gdb_open_flags`, and `__hosted_to_gdb_mode_t`.

## Control Flow
Hosted flow writes filename pointer, filename length including terminator, converted flags, and optional mode into the four-word parameter buffer, invokes `HOSTED_OPEN`, maps errno from word 1, and returns word 0. Unhosted flow returns `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled. It also depends on `<stdarg.h>` and `<string.h>` for the variadic mode argument and filename length.

## Integration Points
Provides the file descriptors consumed by `read`, `write`, `lseek`, `isatty`, and related hosted wrappers.

## Risks
No null filename guard is present. The flag converter only maps a subset of host flags, so unsupported bits are silently dropped.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
