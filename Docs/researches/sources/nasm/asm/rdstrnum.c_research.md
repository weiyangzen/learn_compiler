# Research: sources/nasm/asm/rdstrnum.c

## Purpose
Converts a NASM string constant into an integer value when a string is used in an integer constant context. This is binary packing, not textual numeric parsing.

## Important APIs/data structures
Exports `readstrnum(char *str, int length, bool *warn)`. It returns an `int64_t` little-endian packed value and sets `*warn` when more than eight input bytes are supplied.

## Control flow
The function clears the warning flag, clamps length to eight bytes if needed, then loops over each byte and shifts it by `i * 8` into the return value.

## Dependencies
Includes `compiler.h`, `nasmlib.h`, and `nasm.h` for fixed-width integer types, NASM boolean definitions, and project declarations.

## Integration points
Used by expression handling when string literals appear where integer constants are expected. It complements `quote.c` string parsing and scanner tokenization.

## Risks
The conversion is explicitly little-endian and truncates long strings. Callers must surface the warning because silent truncation can otherwise change assembled constants.

## Test/build signals
Tests should cover empty strings, one through eight bytes, nine or more bytes, signed-looking high bytes, and consistency with parser diagnostics for long character constants.
