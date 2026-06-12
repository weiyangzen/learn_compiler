# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sys/io.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sys/io.h` declares port-I/O privilege calls and inline in/out instruction helpers for i386. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_SYS_IO_H. Extern declarations include extern int ioperm (unsigned long int __from`, `unsigned long int __num,`, `extern int iopl (int __level) __THROW`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is a public `<sys/...>` architecture header used by applications, debuggers, core-dump tooling, or low-level code that needs Linux i386 ABI data structures.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
