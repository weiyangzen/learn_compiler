# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/copysign.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/copysign.S implements i386 copysign`, `copysignf`, `and copysignl by copying sign bits in the argument slots. It is scoped to the i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `copysign`, `copysignf`, `copysignl. Important macros include _ERRNO_H. Visibility and alias directives include libc_hidden_def(copysign)`, `libc_hidden_def(copysignf)`, `libc_hidden_def(copysignl)`.

## Control Flow

Each entry loads the sign word from the second floating-point argument, combines it with the magnitude word from the first argument, writes the adjusted word back to the return slot, and returns without calling the kernel.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`, `#include <bits/errno.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The main risks are architecture ABI mismatch, assembler portability issues, and hidden/public alias mistakes that change the exported libc surface.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; building representative libc and application code that uses the exported API.
