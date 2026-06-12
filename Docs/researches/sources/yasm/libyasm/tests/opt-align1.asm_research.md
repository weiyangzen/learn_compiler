# Research: sources/yasm/libyasm/tests/opt-align1.asm

## Purpose

`opt-align1.asm` tests optimizer interaction between conditional jumps, `times`, and `align`.

## Important APIs/Data Structures

The fixture uses `je`, `times N nop`, `align 8`, and labels `label1`/`label2`.

## Control Flow

The optimizer computes branch distances while accounting for a later alignment bytecode that can absorb or shift offsets. Jump expansion decisions before and after the `align` must converge to the expected layout.

## Dependencies

It depends on x86 conditional jump expansion, TIMES handling, alignment bytecodes, section optimizer offset setters, and binary output.

## Integration Points

This directly exercises the offset-setter logic described in `section.c`.

## Risks

Alignment can change after branch expansion; a bug may over-expand jumps or fail to update spans crossing the alignment.

## Test and Build Signals

The expected `.hex` output should match final jump encodings, NOP padding, and alignment fill.
