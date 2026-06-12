# Research: sources/yasm/libyasm/tests/times-res.asm

## Purpose
Tests interaction of `times` with reserve directives and zero-length reservations.

## Important APIs/Data Structures
Contains `times 5 resb 4`, `times 0 resb 2`, and `times 1 resb 0`.

## Control Flow
The assembler must multiply repeat counts and reserve sizes, ignore zero repeats, and tolerate a zero-byte reservation when repeated once.

## Dependencies
Depends on `times` directive handling, `resb` validation, and uninitialized bytecode length accounting.

## Integration Points
Integrates repeat-count evaluation with reserve bytecode generation.

## Risks
Risk is treating `times` on `resb` as emitted bytes, rejecting legal zero-result reservations, or miscomputing BSS length.

## Test/Build Signals
Signal is successful assembly with reserved size equivalent to only the nonzero effective reservation.
