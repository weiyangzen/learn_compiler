# Research: sources/valgrind/none/tests/x86/shift_ndep.c

## Purpose

`shift_ndep.c` tests whether a variable shift by zero preserves Valgrind's carry-flag dependency state. It targets a subtle lazy-flag bug where a zero-count shift must leave flags unchanged.

## Important APIs/Data Structures

The file includes `tests/asm.h` and `<stdio.h>`, defines `shift_ndep(void)`, and uses local variables `char shift_amt = 0` and `int x = -2`. The inline assembly names operands with GCC extended-asm labels for `x` and `shift_amt`.

## Control Flow

`shift_ndep` sets CF with `stc`, increments `x`, shifts `x` left by `%cl` where `%cl` is zero, then executes `adc $0, x`. If CF was preserved through the zero-count shift, `x` becomes `0`; otherwise it becomes `-1`. `main` prints `Passed` or `Failed` based on that result.

## Dependencies

The source depends on GCC inline assembly, x86 `stc`, `inc`, variable `shl`, and `adc` semantics. The included `tests/asm.h` is not used directly in this file but is part of the surrounding test style.

## Integration Points

It integrates directly with Valgrind's x86 lazy condition-code machinery, especially the `CC_NDEP` state referenced in comments. It is a focused regression for interactions between flag-producing arithmetic, zero-count shifts, and later carry-consuming arithmetic.

## Risks

The main risk is treating all shifts as flag producers regardless of shift count. Another risk is compiler constraint misuse, but the code correctly forces the shift count through `%cl` with the `"c"` constraint and keeps `x` read/write.

## Test/Build Signals

The expected runtime signal is `Passed (0).` A `Failed (-1).` line indicates carry was lost across the zero-count shift and points to a flag-dependency regression.
