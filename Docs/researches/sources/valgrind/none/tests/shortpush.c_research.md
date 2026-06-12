# Research: sources/valgrind/none/tests/shortpush.c

## Purpose
Tests simple 16-bit argument passing, multiplication, return-value extension, and process exit code calculation.

## Important APIs/Data Structures
Defines typedef `UShort` for `unsigned short` and function `mul16(UShort a, UShort b)` returning `a * b`.

## Control Flow
`main()` calls `mul16(10,20)`, subtracts 200 from the returned value, and returns that as the exit status. Correct behavior returns 0.

## Dependencies
Has no headers and relies only on standard C integer promotion and calling convention behavior.

## Integration Points
Generic regression for short-sized parameters and returns in Valgrind's CPU/calling-convention handling.

## Risks
Because there is no output, the only signal is exit status. Compiler optimizations may inline the function, but the semantic test remains valid.

## Test/Build Signals
Passing run exits with status 0. Nonzero exit indicates incorrect 16-bit arithmetic or ABI handling.
