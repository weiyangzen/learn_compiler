# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/clone2.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/clone2.S` implements the ia64 `__clone2` wrapper, including stack-size aware argument marshalling and child startup. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `__clone2`, `HIDDEN_JUMPTARGET(_exit). Important macros include CHILD`, `PARENT`.

## Control Flow

The wrapper validates the function and stack arguments, lays out the child startup frame or register arguments, invokes the kernel clone variant, returns in the parent path, and in the child path calls the requested function before exiting with its return value.

## Dependencies

Direct dependencies visible in the file are `#include "sysdep.h"`, `#include <asm/errno.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is process/thread semantic breakage. Incorrect stack alignment, clone flags, child exit handling, TLS/TID argument placement, or errno handling can corrupt parent and child execution.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64`; running fork/vfork/clone smoke tests that verify parent/child return paths and errno.
