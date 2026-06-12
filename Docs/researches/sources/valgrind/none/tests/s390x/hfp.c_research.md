# Research: sources/valgrind/none/tests/s390x/hfp.c

## Purpose
`hfp.c` tests the small subset of hexadecimal floating-point load-lengthened instructions that Valgrind supports.

## Important APIs/Data Structures
The helpers `lder(double prev, float in)` and `lde(double prev, float in)` execute register and memory forms, store the resulting double bits, and print them.

## Control Flow
Each helper loads a previous double and a float input into the required operand class, executes `lder` or `lde`, stores the destination floating register with `std`, and prints input and raw output. `main` runs positive and negative sample values.

## Dependencies
It uses standard I/O and s390x floating-point inline assembly.

## Integration Points
The test documents that HFP is generally unsupported except for these carved-out load-lengthened cases, giving the Valgrind none-tool suite a narrow regression signal.

## Risks
Floating register constraints and storage format are architecture-specific. Output depends on exact floating conversion semantics and formatting.

## Test/Build Signals
Successful execution prints four `lder`/`lde` lines with hexadecimal result words. Build requires s390x floating-point assembler support.
