# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/makecontext.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/makecontext.S` constructs an i386 user context so a later context switch starts at a requested function with stack arguments. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `__makecontext`. Visibility and alias directives include `weak_alias (__makecontext, makecontext)`.

## Control Flow

Control flow is register-state oriented: the entry routine saves or restores machine registers, stack pointers, program counters, signal masks, and floating-point state according to the architecture ABI, then either returns normally or branches to the restored continuation.

## Dependencies

Direct dependencies visible in the file are `#include <sysdep.h>`, `#include "ucontext_i.h"`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The risk is silent control-flow corruption. A wrong offset, missed register, bad signal-mask update, or mismatched floating-point save area can resume execution on a bad stack or with stale callee-saved state.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; running getcontext/makecontext/swapcontext smoke tests with arguments and linked successor contexts.
