# Research: sources/valgrind/none/tests/s390x/popcnt-mi3.c

## Purpose
`popcnt-mi3.c` tests the miscellaneous-instruction-extension 3 full population-count form.

## Important APIs/Data Structures
The helper `test_popcnt(unsigned long op2)` executes an RRF-encoded `popcnt` with mask/function field 8 and prints result plus condition code.

## Control Flow
`main` calls `test_popcnt` on zero, one, high bit, all ones, and a mixed bit pattern.

## Dependencies
It uses standard I/O and s390x `.insn rrf` encoding.

## Integration Points
This complements `popcnt.c`, which tests byte-wise population-count behavior through the older/default encoding.

## Risks
The immediate fields in the raw encoding distinguish the full-count variant; changing them can accidentally test the wrong POPCNT mode.

## Test/Build Signals
Successful output prints one line per input with scalar population count and condition code.
