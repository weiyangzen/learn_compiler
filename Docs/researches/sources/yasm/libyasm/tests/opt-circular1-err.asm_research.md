# Research: sources/yasm/libyasm/tests/opt-circular1-err.asm

## Purpose

`opt-circular1-err.asm` is a negative test for a TIMES expression that depends on the current location and a later label.

## Important APIs/Data Structures

It uses `times (label-$) db 0` followed by `label: db 'Where am I?'`.

## Control Flow

The TIMES count depends on the distance to a label whose position depends on the TIMES count itself, creating a circular reference the optimizer must detect.

## Dependencies

It depends on current-position symbols, TIMES span handling (`span.id <= 0`), circular-reference checks in `section.c`, and diagnostics.

## Integration Points

The fixture directly targets the optimizer's cycle detection pass using interval-tree span dependencies.

## Risks

Without cycle detection, optimization could loop or choose an arbitrary size. The `$` current-position semantics must be represented correctly.

## Test and Build Signals

The expected signal is a circular-reference diagnostic in the `.errwarn` comparison.
