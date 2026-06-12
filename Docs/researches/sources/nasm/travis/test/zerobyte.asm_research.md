# Research: sources/nasm/travis/test/zerobyte.asm

## Purpose
This fixture tests for accidental duplication of REX prefixes and correct handling of zero-byte-length spans in expression calculations.

## Important APIs/Data Structures
It uses `bits 64`, labels `foo` and `bar`, expression `bar-foo`, `add al,r10b`, and descriptor/system instructions using `r8w`, `r8d`, and `r8`.

## Control Flow
The file emits the distance from `foo` to `bar`, defines `foo`, emits one REX-requiring byte instruction, defines `bar`, then emits LLDT/LTR/SLDT/STR/VERR/VERW forms with extended registers.

## Dependencies
It depends on label expression resolution, REX prefix emission, high/low byte register encoding, and system instruction operand validation.

## Integration Points
The paired JSON assembles it as a flat binary and compares `zerobyte.bin`.

## Risks
Extra REX prefixes alter instruction length, which in turn changes `bar-foo`. This fixture is sensitive to both emitted bytes and label-distance side effects.

## Test/Build Signals
A matching `zerobyte.bin` indicates no duplicate REX prefix or instruction-length regression.
