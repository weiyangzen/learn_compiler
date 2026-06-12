# Research: sources/yasm/libyasm/tests/opt-circular2-err.asm

## Purpose

`opt-circular2-err.asm` is a variant circular TIMES test with an added constant offset.

## Important APIs/Data Structures

It uses `times (label-$+1) db 0` followed by `label: db 'NOW where am I?'`.

## Control Flow

The optimizer evaluates a TIMES count that still depends on the label position produced by that same TIMES bytecode, even with `+1` in the expression.

## Dependencies

It depends on expression folding, current-position handling, TIMES span recalculation, and circular-reference diagnostics.

## Integration Points

The fixture verifies that cycle detection is structural and not defeated by a simple constant term.

## Risks

A naive check for exact `label-$` shape could miss this variant and allow unstable optimization.

## Test and Build Signals

The expected `.errwarn` output should report circular reference or equivalent value error.
