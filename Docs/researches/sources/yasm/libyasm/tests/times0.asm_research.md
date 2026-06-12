# Research: sources/yasm/libyasm/tests/times0.asm

## Purpose
Minimal test that `times 0` suppresses an otherwise valid data emission.

## Important APIs/Data Structures
Uses one directive: `times 0 db 1`.

## Control Flow
Repeat count evaluates to zero, so no `db` byte should be emitted and no error should be raised.

## Dependencies
Depends on expression evaluation of repeat counts and data bytecode suppression.

## Integration Points
Integrates the `times` parser with bytecode emission for ordinary data.

## Risks
Risk is either emitting one byte despite zero repeats or rejecting zero as invalid.

## Test/Build Signals
Signal is successful assembly with no output byte from the directive.
