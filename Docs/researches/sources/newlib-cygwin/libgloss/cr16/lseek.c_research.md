# Research: sources/newlib-cygwin/libgloss/cr16/lseek.c

## Purpose

`lseek.c` implements the CR16 low-level `_lseek()` hook for repositioning simulator-hosted file descriptors.

## Important APIs and Data Structures

- Exports `long _lseek(int fd, long offset, int whence)`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_LSEEK)`.

## Control Flow

The function receives a descriptor, offset, and origin value, then transfers directly to the host service layer. The simulator is expected to perform the seek and return the resulting file position or an error result.

## Dependencies

The implementation depends on the CR16 syscall service macro, `SVC_LSEEK`, and ABI-compatible passing of mixed `int` and `long` arguments to the simulator service.

## Integration Points

This file is built into `libsim.a` and supports libc `lseek`, stdio repositioning, and file-size or seek operations on descriptors opened by `_open`.

## Risks

There is no explicit return statement. Large-file behavior depends on the size of `long` in the CR16 ABI and simulator support. Invalid `whence` or descriptor handling is delegated completely to the host service.

## Test and Build Signals

Signals include correct seek results on host-backed files, expected errors for invalid descriptors or offsets, and successful use by stdio operations that require repositioning.
