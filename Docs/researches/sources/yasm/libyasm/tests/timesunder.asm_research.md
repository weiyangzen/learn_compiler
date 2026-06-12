# Research: sources/yasm/libyasm/tests/timesunder.asm

## Purpose
Tests branch and padding interaction where `times` fills up to a target offset below a later label.

## Important APIs/Data Structures
Uses `je label`, `times 82h-($-$$) nop`, then `label:`.

## Control Flow
Assembler sizes the conditional jump, computes padding to offset `0x82`, emits NOPs, and resolves the branch target.

## Dependencies
Depends on x86 conditional jump encoding, current-position arithmetic, and `times` padding.

## Integration Points
Integrates jump relaxation with offset-derived padding.

## Risks
Risk is jump-size expansion changing `$` after padding computation and destabilizing the layout.

## Test/Build Signals
Signal is successful optimized assembly with label landing at the intended offset.
