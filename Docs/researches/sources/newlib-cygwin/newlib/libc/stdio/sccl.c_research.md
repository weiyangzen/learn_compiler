# Research: sources/newlib-cygwin/newlib/libc/stdio/sccl.c

## Purpose
Builds scanf character-class lookup tables for `%[...]` conversions.

## Important APIs/Data Structures
`__sccl`; consumes a format pointer and fills a 256-entry `u_char` table.

## Control Flow
The function handles optional negation, initial literal `]`, ranges, and character insertion while advancing the format pointer to the closing bracket or string end.

## Dependencies
Depends on private stdio declarations and byte-oriented character handling.

## Integration Points
Used by scanf/vfscanf implementations, including nano integer scanning, to evaluate scanset membership efficiently.

## Risks
Range parsing and edge cases such as `]` or `-` as literals are compatibility-sensitive. The table is byte-oriented and not a wide-character scanset.

## Test/Build Signals
Tests should cover positive and negated sets, ranges, literal close bracket, literal dash, empty/malformed sets, and scanner integration.
