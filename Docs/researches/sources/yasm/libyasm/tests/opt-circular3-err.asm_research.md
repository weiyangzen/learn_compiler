# Research: sources/yasm/libyasm/tests/opt-circular3-err.asm

## Purpose

`opt-circular3-err.asm` tests multi-span circular dependencies between two TIMES blocks and four labels.

## Important APIs/Data Structures

It defines `label1`, a TIMES block depending on `label4-label3+1`, `label2`, one byte, `label3`, a TIMES block depending on `label2-label1+1`, and `label4`.

## Control Flow

Each TIMES count depends on a distance influenced by the other TIMES block. The optimizer must build dependency backtraces across spans and report a cycle.

## Dependencies

It depends on expression substitution for symbol differences, TIMES span tracking, interval-tree dependency enumeration, backtrace cycle detection, and error propagation.

## Integration Points

This is the most complex listed circular-reference fixture and directly exercises the `check_cycle()` logic in `section.c`.

## Risks

Cycle detection must work across multiple spans, not only self-referential expressions. Queue ordering bugs can otherwise make the optimizer nonterminating or nondeterministic.

## Test and Build Signals

The expected `.errwarn` output should diagnose the circular dependency deterministically.
