# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/syscall6.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/syscall6.S` implements the i386 helper used when inline syscall macros need six register arguments. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `__libc_i386_syscall6`.

## Control Flow

The assembly marshals libc arguments into the kernel syscall registers, executes the architecture syscall instruction, checks the architecture error convention, branches to `__syscall_error` on failure, and otherwise returns the kernel result to the caller.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is syscall ABI mismatch. Register order, 64-bit argument splitting, page-size assumptions, and negative-error detection must match the kernel exactly or callers receive wrong results or errno values.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running syscall wrapper tests that exercise success and forced-error paths.
