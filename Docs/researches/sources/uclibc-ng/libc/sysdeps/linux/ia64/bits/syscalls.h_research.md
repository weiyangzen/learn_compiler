# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/syscalls.h` defines inline syscall macros and register-loading conventions for this architecture. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_BITS_SYSCALLS_H`, `__IA64_BREAK_SYSCALL`, `BREAK_INSN_1(num)`, `BREAK_INSN(num)`, `DO_INLINE_SYSCALL_NCS(name`, `nr`, `args...)`, `INLINE_SYSCALL_NCS(name`, `nr`, `args...)`, `INTERNAL_SYSCALL_DECL(err)`, `INTERNAL_SYSCALL_NCS(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL_ERROR_P(val`, `err)`, `INTERNAL_SYSCALL_ERRNO(val`, `err)`, `LOAD_ARGS_0()`, `LOAD_REGS_0`, `LOAD_ARGS_1(a1)`, `LOAD_REGS_1. Build variables and targets include _retval = _r8;`, `_retval = -1;					\`, `err = _r10;						\`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <errno.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
