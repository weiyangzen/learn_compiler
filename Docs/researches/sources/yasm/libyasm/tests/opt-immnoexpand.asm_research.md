# Research: sources/yasm/libyasm/tests/opt-immnoexpand.asm

## Purpose
Companion regression for jump optimization where surrounding padding should not force the first conditional jump to expand.

## Important APIs/Data Structures
Uses `times 2 nop`, two `je` instructions, labels, and `push label2-label1`.

## Control Flow
Padding before the first jump changes offsets compared with `opt-immexpand.asm`; the control flow still jumps around NOP blocks but should remain within the short-immediate limit where intended.

## Dependencies
Depends on the same x86 jump relaxation, label resolution, `times`, and expression output machinery.

## Integration Points
Integrates as a boundary case for the optimizer, proving that expansion is conditional on final distance rather than a blanket response to forward references.

## Risks
Risk is pessimistic expansion that changes code size unnecessarily or optimistic sizing that fails at boundary distances.

## Test/Build Signals
Passing assembly and expected byte comparison indicate the branch relaxation boundary is preserved.
