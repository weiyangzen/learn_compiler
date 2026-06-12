# Research: sources/newlib-cygwin/libgloss/mep/read.c

## Purpose
Implements MeP `read` with optional weak direct I/O override.

## Important APIs/Data Structures
Defines `read(int fd, unsigned char *buf, int count)`, references `__mep_read`, and weak `_ioIn(void)`.

## Control Flow
If `_ioIn` is provided, reads characters one by one through it; otherwise delegates to simulator syscall `__mep_read`.

## Dependencies
Depends on `syscalls.S` for `__mep_read` and optional board-provided `_ioIn`.

## Integration Points
Provides libc read path for simulator and board-specific MeP I/O.

## Risks
Weak override behavior can differ from simulator behavior. Byte-at-a-time I/O may block and does not model all read errors.

## Test/Build Signals
Without `_ioIn`, simulator reads should work through trap wrappers; with `_ioIn`, board input should override the syscall path.
