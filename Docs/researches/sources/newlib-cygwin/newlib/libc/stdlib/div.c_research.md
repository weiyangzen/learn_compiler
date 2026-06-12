# Research: sources/newlib-cygwin/newlib/libc/stdlib/div.c

## Purpose
`div.c` implements ANSI integer division returning quotient and remainder in a `div_t` structure.

## Important APIs/Data Structures
`div(int num, int denom)` returns `div_t` with fields `quot` and `rem`.

## Control Flow
The function first uses machine `/` and `%`, then adjusts quotient/remainder if the target's division semantics produced a remainder with the wrong sign for ANSI truncation toward zero. Positive numerator with negative remainder increments quotient and subtracts denominator; negative numerator with positive remainder decrements quotient and adds denominator.

## Dependencies
It depends on `_ansi.h` and `stdlib.h` for `div_t`.

## Integration Points
It is the `int` version of the stdlib division helpers; wider variants live in separate files.

## Risks
Division by zero remains undefined. The adjustment logic exists for portability across older machine division semantics and must preserve `num == rem + denom * quot`.

## Test/Build Signals
Tests should cover all sign combinations, exact division, nonzero remainder, and targets where compiler division already truncates toward zero.
