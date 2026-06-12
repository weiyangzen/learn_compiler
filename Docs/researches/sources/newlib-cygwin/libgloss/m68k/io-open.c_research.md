# Research: sources/newlib-cygwin/libgloss/m68k/io-open.c

## Purpose

`open` wrapper for hosted GDB File-I/O open requests.

## Important APIs and Data Structures

`open(const char *, int, ...)` sends filename pointer/length, converted flags, and optional converted mode through `HOSTED_OPEN`; unhosted returns `ENOSYS`.

## Control Flow

Hosted builds allocate a four-word `gdb_parambuf_t`, fill request-specific words, call `__hosted` with the matching request code, translate returned GDB errno through `__hosted_from_gdb_errno`, and return the host result. Unhosted builds either return a stub value or set `ENOSYS`.

## Dependencies

Depends on `io.h`, the `HOSTED` preprocessor value supplied by `Makefile.in`, standard POSIX/newlib headers, and a board-specific `__hosted` implementation such as `cf-hosted.S` or `fido-hosted.S`.

## Integration Points

Compiled twice by pattern rules into hosted and unhosted archives. Hosted variants provide simulator/GDB-backed syscalls; unhosted variants keep links complete while warning or failing for unavailable host services.

## Risks

Pointer values and structures are passed to an external debugger/simulator, so host support must understand target memory and big-endian encodings. Unhosted semantics are intentionally incomplete and may surprise programs expecting real files.

## Test and Build Signals

Signals include correct object variants in `libhosted.a`/`libunhosted.a`, successful hosted file operations through GDB File-I/O, and deterministic `ENOSYS` behavior in unhosted builds where applicable.
