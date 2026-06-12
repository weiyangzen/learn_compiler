# Research: sources/newlib-cygwin/newlib/libc/stdlib/itoa.c

## Purpose

`itoa.c` implements non-standard integer-to-string conversion helpers for `int` values in arbitrary bases.

## Important APIs/Data Structures

- `__itoa(int value, char *str, int base)` writes the converted representation and returns `str`.
- `itoa(int value, char *str, int base)` is the public wrapper when `_REENT_ONLY` is not defined.

## Control Flow

`__itoa()` handles sign for base 10, repeatedly divides the absolute value by `base` to collect digits in reverse order, emits lowercase alphabetic digits for values above 9, terminates the string, and reverses the generated span. `itoa()` simply delegates.

## Dependencies

`stdlib.h` provides the public declaration environment. The implementation uses only caller-provided storage and integer arithmetic.

## Integration Points

The helper is a compatibility extension often used by embedded code. It complements standard formatting routines without pulling in `printf` machinery.

## Risks

- The API cannot validate the caller's buffer size.
- Invalid bases are not a portable standard contract and can cause surprising output or division behavior.
- Negating the most negative `int` is a boundary case to check for the target implementation.

## Test/Build Signals

Tests should cover bases 2, 8, 10, 16, negative decimal values, negative non-decimal values, zero, large positive values, and invalid base handling if the local contract defines it.
