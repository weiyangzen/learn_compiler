# Research: sources/newlib-cygwin/libgloss/v850/fstat.c

## Purpose

`fstat.c` supplies a minimal V850 `_fstat` implementation that treats every descriptor as a character device.

## Important APIs/Data Structures

- Entry point: `_fstat(int file, struct stat *st)`.
- Writes `st->st_mode = S_IFCHR`.
- Returns `0` without a trap call.

## Control Flow

The function ignores the descriptor, initializes the mode field, and returns success. It does not fill size, block, inode, or timestamps.

## Dependencies

It includes standard type/stat headers and `sys/syscall.h` for consistency with neighboring wrappers, but does not use `TRAP0`.

## Integration Points

Newlib uses `_fstat` to decide whether descriptors are terminal-like. This implementation supports console-oriented simulator programs.

## Risks

Any descriptor appears valid and character-based. Code depending on file size or regular-file metadata receives incomplete data.

## Test/Build Signals

Runtime tests should verify `isatty`/stdio line buffering expectations and ensure callers tolerate the sparse `struct stat`.
