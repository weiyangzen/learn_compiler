# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/bits/syscalls.h` defines inline syscall macros and register-loading conventions for this architecture. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS_X86_UPTOFIVE(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL_NCS_X86_0`, `INTERNAL_SYSCALL_NCS_X86_1`, `INTERNAL_SYSCALL_NCS_X86_2`, `INTERNAL_SYSCALL_NCS_X86_3`, `INTERNAL_SYSCALL_NCS_X86_4`, `INTERNAL_SYSCALL_NCS_X86_5`, `INTERNAL_SYSCALL_NCS_X86_6(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL_NCS(name`, `err`, `nr`, `args...)`, `LOADARGS_0`, `LOADARGS_1`, `LOADARGS_2`, `LOADARGS_3. Extern declarations include extern long __libc_i386_syscall6(unsigned long`, `...)`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <errno.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
