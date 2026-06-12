# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/__syscall_error.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/__syscall_error.c` is the architecture error trampoline used by syscall assembly stubs to convert negative kernel returns into `errno` and the libc `-1` convention. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `__syscall_error`.

## Control Flow

Assembly syscall stubs jump here with the negative errno value in the architecture return register. The C/inline-assembly body stores the positive errno through libc errno machinery and returns `-1` using the calling convention expected by the original caller.

## Dependencies

Direct dependencies visible in the file are `#include <errno.h>`, `#include <features.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is syscall ABI mismatch. Register order, 64-bit argument splitting, page-size assumptions, and negative-error detection must match the kernel exactly or callers receive wrong results or errno values.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64`; running syscall wrapper tests that exercise success and forced-error paths.
