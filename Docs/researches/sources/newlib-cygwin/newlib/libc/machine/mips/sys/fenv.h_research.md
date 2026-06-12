# Research: sources/newlib-cygwin/newlib/libc/machine/mips/sys/fenv.h

## Purpose

`sys/fenv.h` defines the MIPS floating-point environment types, constants, and low-level FCSR access macros used by the fenv implementation headers.

## Important APIs and Data Structures

The important data types are `fenv_t` and `fexcept_t`, both `int`. It defines exception flags for soft-float and hard-float layouts, rounding constants, `FE_DFL_ENV`, `_ENABLE_SHIFT`, `_ENABLE_MASK`, `_FCSR_CAUSE_SHIFT`, `__cfc1`, and `__ctc1`.

## Control Flow

There is no runtime flow except the inline assembly macros. Preprocessor guards choose soft-float versus hard-float flag encodings and reject configurations where neither mode macro is set.

## Dependencies

It depends on `<sys/_types.h>`, compiler-defined `__mips_soft_float` or `__mips_hard_float`, and coprocessor-one access in hard-float builds.

## Integration Points

This is the base MIPS machine header included by public `<fenv.h>` logic and the hard/soft implementation headers.

## Risks

Wrong flag positions would make all fenv operations report or modify incorrect FCSR bits. The compile-time mode check is important because using hard-float accessors in soft-float code would be invalid.

## Test and Build Signals

Build signals are clean preprocessing in exactly one float mode. Runtime tests should compare constants against ABI documentation and exercise fenv operations through the public header.
