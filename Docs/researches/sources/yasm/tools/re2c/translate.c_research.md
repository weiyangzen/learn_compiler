# Research: sources/yasm/tools/re2c/translate.c

## Purpose
`translate.c` defines byte translation tables for ASCII identity and ASCII/EBCDIC cross-generation modes.

## Important APIs/Data Structures
- `asc2asc[256]` is the identity table.
- `asc2ebc[256]` maps ISO-8859-1-like ASCII bytes to EBCDIC Code Page 37 bytes.
- `ebc2asc[256]` maps EBCDIC back to ASCII.
- `xlat` and `talx` are mutable pointers initially set to identity translation.

## Control Flow
There is no function control flow. `main.c` switches `xlat = asc2ebc` and `talx = ebc2asc` when `-e` is selected.

## Dependencies
It includes `globals.h`, which declares the arrays and pointers.

## Integration Points
`actions.c` uses `xlat` while interpreting escaped/string characters, and `dfa.c` uses `talx` while printing generated character literals.

## Risks
The tables are global mutable state and affect all subsequent regex parsing in the process. Correctness depends on the table matching the target compiler/runtime character set assumptions.

## Test/Build Signals
Generate scanners with and without `-e` for character classes and escaped characters, then inspect or compile the output for expected translated literals.
