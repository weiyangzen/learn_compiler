# Research: sources/newlib-cygwin/libgloss/cr16/fstat.c

## Purpose

`fstat.c` provides a CR16 low-level `_fstat()` implementation that treats all descriptors as character devices. It exists to satisfy libc and stdio metadata queries in a no-filesystem runtime.

## Important APIs and Data Structures

- Exports `int _fstat(int fd, struct stat *buf)`.
- Uses `struct stat` and `S_IFCHR`.
- Sets `buf->st_mode` and `buf->st_blksize`.

## Control Flow

The function ignores the descriptor identity, marks the supplied stat buffer as a character device, sets block size to zero, and returns success.

## Dependencies

The file depends on newlib `_ansi.h` and `sys/stat.h`. It does not call the CR16 simulator service layer.

## Integration Points

This source is built into `libsim.a` and supports stdio decisions about terminal-like behavior and buffering. It complements `_isatty`, which also reports terminal behavior.

## Risks

All descriptors appear as character devices, even files opened through host services. File size, timestamps, inode, and permission fields are not populated. Passing a null `buf` would write through a null pointer.

## Test and Build Signals

Signals include successful `fstat` calls from libc, `st_mode` containing `S_IFCHR`, and stdio using terminal-style behavior without unresolved syscall references.
