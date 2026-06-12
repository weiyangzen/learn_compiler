# Research: sources/yasm/libyasm/tests/expr-fold-level.asm

## Purpose

`expr-fold-level.asm` checks expression folding across labels, EQU values, and address differences.

## Important APIs/Data Structures

The fixture uses labels `begin` and `end`, `A equ 09000h`, and `a dd (A+(end-begin)+3)`.

## Control Flow

Assembly resolves `A`, computes the distance from `begin` to `end`, adds the constant 3, and emits the resulting doubleword at label `a`.

## Dependencies

It depends on expression tree folding, symbol distance calculation, EQU lookup, section-relative offsets, and data emission.

## Integration Points

The fixture exercises expression simplification used by both parser-time constants and optimizer/final value resolution.

## Risks

Premature or insufficient folding of `(end-begin)` can leave a non-absolute expression or miscompute the distance around the emitted data.

## Test and Build Signals

The expected `.hex` output should match a single doubleword for the folded expression.
