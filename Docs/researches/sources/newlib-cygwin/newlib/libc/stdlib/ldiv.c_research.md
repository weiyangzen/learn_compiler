# Research: sources/newlib-cygwin/newlib/libc/stdlib/ldiv.c

## Purpose

`ldiv.c` implements the standard quotient/remainder helper for `long` division.

## Important APIs/Data Structures

- `ldiv(long numer, long denom)` returns an `ldiv_t` result.

## Control Flow

The function computes `numer / denom` and `numer % denom`, stores them in `.quot` and `.rem`, and returns the struct by value.

## Dependencies

`_ansi.h` and `stdlib.h` provide declarations and `ldiv_t`.

## Integration Points

This helper is used where callers need quotient and remainder together with standard signed-division semantics.

## Risks

- Division by zero and `LONG_MIN / -1` remain C operator hazards; struct return ABI must match `<stdlib.h>`.

## Test/Build Signals

Tests should cover all sign combinations, exact and inexact division, zero numerator, and ABI compatibility for `ldiv_t` field order.
