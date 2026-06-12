# Research: sources/newlib-cygwin/libgloss/mep/write.c

## Purpose
Implements MeP `write` with optional weak direct output override.

## Important APIs/Data Structures
Defines `write(int fd, unsigned char *buf, int count)`, references `__mep_write`, and weak `_ioOut(int)`.

## Control Flow
If `_ioOut` is provided, emits bytes one at a time through it; otherwise delegates to simulator syscall `__mep_write`.

## Dependencies
Depends on `syscalls.S` for `__mep_write` and optional board `_ioOut`.

## Integration Points
Backs libc write/stdout for both simulator and board-specific MeP configurations.

## Risks
Weak override path may ignore file descriptor and errors. Simulator and direct I/O paths can differ in buffering and newline behavior.

## Test/Build Signals
Console output should work through simulator by default and through board-provided `_ioOut` when linked.
