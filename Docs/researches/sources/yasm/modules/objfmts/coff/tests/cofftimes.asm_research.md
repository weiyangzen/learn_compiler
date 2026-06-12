# Research: sources/yasm/modules/objfmts/coff/tests/cofftimes.asm

## Purpose
Regression fixture for `times` expansion inside multiple COFF sections.

## Important APIs/Data Structures
Uses `[section .text]`, `[section .data]`, `[section .foo]`, `[section .bar]`, ordinary `mov` instructions, and `times` repeat counts.

## Control Flow
Emits two instructions in `.text`, repeats one instruction once in `.data`, emits normal and repeated instructions in `.foo`, then emits two repeated instruction runs in `.bar`.

## Dependencies
Depends on x86 instruction encoding, `times` expansion, section size accounting, COFF section headers, and raw object comparison.

## Integration Points
Run by `coff_test.sh` through the shared `out_test.sh` harness.

## Risks
Repeated instructions in nonstandard sections can reveal mismatches between bytecode length calculation and actual emitted data.

## Test/Build Signals
Passing means the COFF object dump matches `cofftimes.hex`.
