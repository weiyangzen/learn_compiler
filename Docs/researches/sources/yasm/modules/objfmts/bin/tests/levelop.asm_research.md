# Research: sources/yasm/modules/objfmts/bin/tests/levelop.asm

## Purpose
This fixture tests expression leveling and precedence for label differences inside memory operands.

## Important APIs/Data Structures
It defines labels `test1` and `test2`, then emits two `mov word [address], 0x0000` instructions: one using parentheses around `test2 - test1`, and one relying on operator precedence.

## Control Flow
Runtime flow is linear and minimal. The important behavior is assembly-time expression evaluation before `test2` is defined.

## Dependencies
It depends on forward-label resolution, expression tree leveling, binary output value folding, and x86 memory operand encoding.

## Integration Points
`bin_test.sh` compares this fixture's raw bytes against `levelop.hex`.

## Risks
Expression simplification must preserve equivalence between the parenthesized and unparenthesized forms. Incorrect precedence can change displacement bytes.

## Test/Build Signals
A passing test emits identical intended address calculations for both instructions as captured in `levelop.hex`.
