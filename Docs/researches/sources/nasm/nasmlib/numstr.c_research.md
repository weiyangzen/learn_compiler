# Research: sources/nasm/nasmlib/numstr.c

## Purpose
Converts unsigned integer values to strings in arbitrary NASM-supported bases using lower- or upper-case digit alphabets.

## Important APIs/Data Structures
Defines `nasmlib_digit_chars[2]` and exports `numstr(char *buf, size_t buflen, uint64_t n, int digits, unsigned int base, bool ucase)`.

## Control Flow
`numstr` validates base and buffer size, interprets nonpositive `digits` as minimum digits plus "continue while value remains", fills the buffer backward from the end, moves the result to the front, and returns character count excluding NUL.

## Dependencies
Depends on `nasmlib.h`, `nasm_digit_chars`, `NUMSTR_MAXBASE`, and standard memory movement.

## Integration Points
Used wherever NASM needs formatted numeric constants independent of libc formatting quirks or with bases beyond decimal/hex.

## Risks
Returns `-1` for invalid base or zero buffer, but truncation due to too-small buffers returns the produced length rather than an explicit error. Callers must size buffers conservatively.

## Test/Build Signals
Tests should cover base 2, 10, 16, high bases, uppercase/lowercase alphabets, fixed digits, minimum digits, and small buffers.
