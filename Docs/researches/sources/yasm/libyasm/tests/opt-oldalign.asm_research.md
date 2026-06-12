# Research: sources/yasm/libyasm/tests/opt-oldalign.asm

## Purpose
Tests legacy alignment expression syntax using `times ($$-$) & 1Fh nop` between two instructions.

## Important APIs/Data Structures
Uses `$$` section origin, `$` current position, bitwise `&`, hexadecimal `1Fh`, `times`, and `nop` as the fill instruction.

## Control Flow
Assembler emits `mov ax,5`, evaluates the negative current offset mask expression to determine padding count, emits NOP fill, then emits `mov bx,5`.

## Dependencies
Depends on NASM current-position symbols, expression folding, bitwise operators, and `times` repetition.

## Integration Points
Integrates expression evaluation with bytecode offset tracking and alignment-like padding generation.

## Risks
Risk is mishandling signed current-position arithmetic or bitwise masking, which could produce huge or negative repeat counts.

## Test/Build Signals
Build/test signal is successful assembly with stable padding length and no `times` count error.
