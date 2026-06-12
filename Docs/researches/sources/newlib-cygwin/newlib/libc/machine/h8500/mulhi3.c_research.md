# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/mulhi3.c

## Purpose
Provides a simple 16-bit multiply helper `__mulhi3` for H8/500.

## Important APIs/Data Structures
Exports `short __mulhi3(short a, short b)`. Internal state is an `int` accumulator and shifted operands.

## Control Flow
Loops while `a` is nonzero; when the low bit of `a` is set, adds `b` to the accumulator, then shifts operands. The source as shown shifts only inside the conditional block, which is semantically risky for even `a` values.

## Dependencies
Depends on compiler helper naming and C integer behavior for shifts of signed values.

## Integration Points
Potentially used by compiler-generated 16-bit multiplication, although `mulsi3.c` also defines `__mulhi3`.

## Risks
The loop placement appears hazardous: if `a` is even and nonzero, it may not shift and can loop forever. Duplicate symbol risk exists if both `mulhi3.c` and `mulsi3.c` are built.

## Test/Build Signals
Build/link should reveal duplicate symbols if both files are included. Runtime tests must include even multiplicands, zero, negative values, and compare to native multiplication.
