# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/posix_fadvise64.c

## Purpose

This file implements the MIPS `posix_fadvise64` large-file wrapper, preserving 64-bit offset and length values across MIPS syscall ABI constraints.

## Important APIs and Data Structures

The public API is `int posix_fadvise64(int fd, off64_t offset, off64_t len, int advice)`. It uses fadvise syscall numbers and internal syscall macros that split/pass 64-bit values correctly.

## Control Flow

The function arranges the descriptor, 64-bit offset, 64-bit length, and advice arguments for the kernel, performs the syscall, and returns POSIX-style error numbers directly.

## Dependencies

It depends on large-file types, `<fcntl.h>`, `<sys/syscall.h>`, and the MIPS 64-bit syscall argument alignment convention.

## Integration Points

It integrates with large-file applications and generic uClibc fadvise declarations when advanced realtime support is enabled.

## Risks

Argument splitting is the central risk: one misplaced register changes offset or length. Large-file aliasing must also stay consistent with `__USE_FILE_OFFSET64` expectations.

## Test/Build Signals

Build signals are advanced realtime plus large-file builds. Runtime signals include advice over offsets larger than 32 bits and expected positive errors for invalid parameters.
