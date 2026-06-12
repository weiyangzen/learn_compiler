# Research: sources/nasm/test/riprel.pl

## Purpose
Perl generator for riprel.asm. It prints the Testname metadata and emits the cross-product of address defaults, segment overrides, explicit abs/rel, a32/a64, dword/qword qualifiers, address constants, and destination registers.

## Important APIs/Data Structures
Uses simple Perl foreach loops and print statements; generated NASM constructs are DEFAULT, BITS 64, MOV, segment overrides, address-size modifiers, and label foo.

## Control Flow
Execution streams source text to stdout. The nested loop order defines the exact instruction ordering consumed by riprel.asm comparisons.

## Dependencies
Depends only on Perl and NASM syntax knowledge embedded in the string templates.

## Integration Points
Used as the source-of-truth generator for the checked-in riprel.asm fixture, although the harness normally assembles riprel.asm directly.

## Risks
Changing loop order or spacing changes expected output and can make regenerated riprel.asm differ substantially. The generator does not validate the legality of emitted combinations.

## Test/Build Signals
Validation is indirect: regenerate riprel.asm and run the riprel -O0/-Ox assembly tests to compare riprel.bin and diagnostics.
