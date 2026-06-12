# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/bits/mathinline.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/bits/mathinline.h` contains architecture inline math hooks; on i386 it exposes i387-heavy inline routines, while ia64 keeps only the inline macro scaffolding. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `__MATH_INLINE`, `isgreater(x`, `y)`, `isgreaterequal(x`, `y)`, `isless(x`, `y)`, `islessequal(x`, `y)`, `islessgreater(x`, `y)`, `isunordered(x`, `y)`, `__inline_mathop(func`, `op)`, `__inline_mathopNP(func`, `op)`, `__inline_mathop_(float_type`, `func`, `op)`, `__inline_mathopNP_(float_type`, `func`, `op)`, `__inline_mathop_decl(func`, `op`, `params...)`, `__inline_mathop_declNP(func`, `op`, `params...)`, `__inline_mathop_decl_(float_type`, `func`, `op`, `params...). Build variables and targets include __value += 1.0;							      \`, `__temp = __builtin_expm1l (__x);					      \`, `__temp += __value;							      \`, `__cwtmp = (__cw & 0xf3ff) | 0x0400; /* rounding down */		      \`, `__cwtmp = (__cw & 0xf3ff) | 0x0800; /* rounding up */			      \`, `__value = logl (1.0 + __x);						      \`, `u.__d = __x;`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
