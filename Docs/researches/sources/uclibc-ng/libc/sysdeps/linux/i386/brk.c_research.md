# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/brk.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/brk.c` implements the i386 `brk` wrapper and maintains the hidden `__curbrk` program-break cache. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `brk. Build variables and targets include __curbrk = newbrk;. Visibility and alias directives include /* This must be initialized data because commons can't have aliases.  */`, `libc_hidden_def(brk)`.

## Control Flow

The wrapper issues the kernel `brk` syscall, compares the returned break against the requested address, updates `__curbrk` on success, and routes failure through `ENOMEM`/`__syscall_error` before returning the libc status.

## Dependencies

Direct dependencies visible in the file are `#include <errno.h>`, `#include <unistd.h>`, `#include <sys/syscall.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is syscall ABI mismatch. Register order, 64-bit argument splitting, page-size assumptions, and negative-error detection must match the kernel exactly or callers receive wrong results or errno values.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running syscall wrapper tests that exercise success and forced-error paths.
