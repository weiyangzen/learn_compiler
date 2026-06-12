# Research: sources/yasm/libyasm/tests/absloop-err.asm

## Purpose

`absloop-err.asm` is a negative fixture for absolute-section handling and circular absolute-origin references.

## Important APIs/Data Structures

It uses an absolute-location directive targeting `x`, labels `label1` and `x`, a switch back to `[section .text]`, and an instruction referencing memory at symbol `x`.

## Control Flow

Assembly first sets the absolute location to unresolved `x`, defines `label1`, resets absolute location to `label1`, defines `x`, then emits a text-section memory reference. This creates a loop in absolute address evaluation that should be diagnosed.

## Dependencies

The fixture depends on section switching, absolute-origin bytecodes, symbol resolution, expression/value finalization, and error reporting.

## Integration Points

It is part of the `libyasm_test.sh` assembly harness with an expected `.errwarn` file.

## Risks

Absolute-origin expressions can interact with symbol offsets and section state; accepting this source silently would indicate a circular-reference bug.

## Test and Build Signals

The expected signal is a deterministic error/warning comparison rather than successful binary output.
