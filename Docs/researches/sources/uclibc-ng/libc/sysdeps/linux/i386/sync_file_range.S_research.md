# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sync_file_range.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sync_file_range.S` implements the i386 `sync_file_range` wrapper with six-register syscall marshalling. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `sync_file_range`. Important macros include `_ERRNO_H`. Visibility and alias directives include `libc_hidden_def(sync_file_range)`.

## Control Flow

The assembly marshals libc arguments into the kernel syscall registers, executes the architecture syscall instruction, checks the architecture error convention, branches to `__syscall_error` on failure, and otherwise returns the kernel result to the caller.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`, `#include <bits/errno.h>`, `#include <sys/syscall.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is syscall ABI mismatch. Register order, 64-bit argument splitting, page-size assumptions, and negative-error detection must match the kernel exactly or callers receive wrong results or errno values.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running syscall wrapper tests that exercise success and forced-error paths.
