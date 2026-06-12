# Research: sources/newlib-cygwin/libgloss/nios2/io-rename.c

## Purpose
Implements hosted file rename for Nios II through the newlib `_rename` hook.

## Important APIs/Data Structures
Exports `int _rename(const char *oldpath, const char *newpath)`. Uses `HOSTED_RENAME`, string lengths including terminators, and errno conversion.

## Control Flow
Hosted flow passes old and new pathname pointers plus lengths in the four parameter words, invokes `__io_hosted`, maps errno from word 1, and returns word 0. Unhosted flow returns `ENOSYS`.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled. It also depends on `<stdio.h>` and `<string.h>`.

## Integration Points
Integrated by newlib's rename path rather than the public `rename` symbol directly; host behavior follows GDB File-I/O rename semantics.

## Risks
Null paths would fault in `strlen`. Host filesystem semantics may differ from target expectations, especially for cross-directory renames.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
