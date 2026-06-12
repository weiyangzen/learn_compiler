# Research: sources/newlib-cygwin/libgloss/mips/fstat.c

## Purpose
Minimal `fstat` implementation for no-filesystem MIPS libgloss environments.

## Important APIs/data structures
Exports `fstat(int fd, struct stat *buf)`. It sets `buf->st_mode` to `S_IFCHR` and `buf->st_blksize` to zero.

## Control flow
The function ignores the file descriptor, marks every descriptor as character-device-like, and returns success.

## Dependencies
Depends on `<sys/stat.h>` and local `glue.h`. It uses a `nomips16` attribute when compiling for MIPS16.

## Integration points
Used by newlib system call stubs so standard library code can treat monitor-backed stdin/stdout/stderr as terminal-like handles.

## Risks
It reports success for every descriptor, so code that expects real filesystem metadata may behave incorrectly. Block size zero may be surprising to buffered I/O consumers.

## Test/build signals
Build should expose a single `fstat` symbol. Runtime checks should confirm libc startup and stdio do not fail when asking for descriptor status.
