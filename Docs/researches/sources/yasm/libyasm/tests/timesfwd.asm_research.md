# Research: sources/yasm/libyasm/tests/timesfwd.asm

## Purpose
Tests a `times` expression that uses forward labels in 64-bit text.

## Important APIs/Data Structures
Declares `.text`, `[bits 64]`, then `times (foo-bar+$$-$)&7 nop` before labels `foo` and `bar` with `inc` instructions.

## Control Flow
The repeat count cannot be fully known until forward labels and current offsets are resolved, so assembly must defer and converge the padding calculation.

## Dependencies
Depends on forward symbol resolution, current-position symbols, bitwise expression handling, 64-bit x86 instruction lengths, and `times`.

## Integration Points
Integrates optimizer/finalization passes with repeat-count expressions that refer to future bytecodes.

## Risks
Risk is premature evaluation of unresolved labels, negative repeat counts, or non-converging size calculation.

## Test/Build Signals
Signal is successful assembly and expected alignment padding before `foo`.
