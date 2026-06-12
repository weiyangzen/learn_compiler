# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sys/user.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sys/user.h` defines i386 user-mode register and core-dump structures shared with debugging APIs. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_SYS_USER_H`, `NBPG`, `UPAGES`, `HOST_TEXT_START_ADDR`, `HOST_STACK_END_ADDR. Important structures include user_fpregs_struct`, `user_fpxregs_struct`, `user_regs_struct`, `user`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <bits/uClibc_page.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is a public `<sys/...>` architecture header used by applications, debuggers, core-dump tooling, or low-level code that needs Linux i386 ABI data structures.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
