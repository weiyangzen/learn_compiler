# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/mathdef.h

## Purpose

`bits/mathdef.h defines x86_64 math type aliases and libm constants such as float_t`, `double_t`, and ilogb sentinels.

## Important APIs and Data Structures

Visible declarations include macros `_MATH_H_MATHDEF`, `FP_ILOGB0`, `FP_ILOGBNAN`, `__NO_LONG_DOUBLE_MATH`, `types or tagged layouts float_t`, `double_t`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the math scalar typedefs and floating-classification constants visible to libc internals or applications; notable gates are `!defined _MATH_H && !defined _COMPLEX_H`, `defined __USE_ISOC99 && defined _MATH_H && !defined _MATH_H_MATHDEF`, `__WORDSIZE == 64 || (defined __FLT_EVAL_METHOD__ && __FLT_EVAL_METHOD__ == 0)`, `!defined __NO_LONG_DOUBLE_MATH && !defined __UCLIBC_HAS_LONG_DOUBLE_MATH__`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/wordsize.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are compiler-mode differences around excess precision and long-double support, which can change overload expectations in math headers.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
