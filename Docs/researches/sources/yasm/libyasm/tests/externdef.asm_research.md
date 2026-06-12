# Research: sources/yasm/libyasm/tests/externdef.asm

## Purpose

`externdef.asm` checks diagnostics for a symbol declared extern and then defined locally.

## Important APIs/Data Structures

The fixture contains `extern foo` followed by label definition `foo:`.

## Control Flow

Assembly declares `foo` with extern visibility, then defines the same symbol as a label. Symbol logic should warn or otherwise report the extern/defined conflict according to expected diagnostics while still producing defined symbol state.

## Dependencies

It depends on directive handling in `section.c`, symbol declaration/definition rules in `symrec.c`, parser label handling, and error/warning output.

## Integration Points

The fixture is listed with both `.errwarn` and `.hex`, indicating it checks diagnostic behavior and output.

## Risks

Visibility combination rules are subtle; a regression could silently accept an invalid combination, reject too hard, or lose the final label definition.

## Test and Build Signals

Expected signals are matching warning/error text and matching binary output for the otherwise empty or minimal object.
