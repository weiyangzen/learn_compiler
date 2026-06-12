# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/mmap64.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/mmap64.S` implements i386 `mmap64` through `mmap2`, validating page alignment and splitting the 64-bit offset for registers. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `mmap64`, `L_einval. Important macros include _ERRNO_H`, `LINKAGE`, `PTR_SIZE`, `SVRSP`, `PARMS`, `ADDR`, `LEN`, `PROT`, `FLAGS`, `FD`, `OFFLO`, `OFFHI`.

## Control Flow

The assembly marshals libc arguments into the kernel syscall registers, executes the architecture syscall instruction, checks the architecture error convention, branches to `__syscall_error` on failure, and otherwise returns the kernel result to the caller.

## Dependencies

Direct dependencies visible in the file are `#include <_lfs_64.h>`, `#include <bits/errno.h>`, `#include <sys/syscall.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is syscall ABI mismatch. Register order, 64-bit argument splitting, page-size assumptions, and negative-error detection must match the kernel exactly or callers receive wrong results or errno values.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running syscall wrapper tests that exercise success and forced-error paths.
