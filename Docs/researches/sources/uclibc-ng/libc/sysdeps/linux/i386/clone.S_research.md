# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/clone.S` implements the i386 `clone` wrapper, including child-stack setup, argument marshalling, and child exit handling. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `clone`, `__error. Important macros include _ERRNO_H`, `LINKAGE`, `PTR_SIZE`, `PARMS`, `FUNC`, `STACK`, `FLAGS`, `ARG`, `PTID`, `TLS`, `CTID. Visibility and alias directives include weak_alias(clone`, `__clone)`.

## Control Flow

The wrapper validates the function and stack arguments, lays out the child startup frame or register arguments, invokes the kernel clone variant, returns in the parent path, and in the child path calls the requested function before exiting with its return value.

## Dependencies

Direct dependencies visible in the file are `#include <bits/errno.h>`, `#include <sys/syscall.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is process/thread semantic breakage. Incorrect stack alignment, clone flags, child exit handling, TLS/TID argument placement, or errno handling can corrupt parent and child execution.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running fork/vfork/clone smoke tests that verify parent/child return paths and errno.
