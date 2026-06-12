# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/fork.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/fork.S` implements ia64 `fork` by issuing `clone` with a `SIGCHLD` exit signal. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `fork. Important macros include _SIGNAL_H. Visibility and alias directives include strong_alias(fork,__libc_fork)`, `libc_hidden_def(fork)`.

## Control Flow

The assembly marshals libc arguments into the kernel syscall registers, executes the architecture syscall instruction, checks the architecture error convention, branches to `__syscall_error` on failure, and otherwise returns the kernel result to the caller.

## Dependencies

Direct dependencies visible in the file are `#include "sysdep.h"`, `#include <bits/signum.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is process/thread semantic breakage. Incorrect stack alignment, clone flags, child exit handling, TLS/TID argument placement, or errno handling can corrupt parent and child execution.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64`; running fork/vfork/clone smoke tests that verify parent/child return paths and errno.
