# Research: sources/yasm/libyasm/tests/expr-wide-ident.asm

## Purpose

`expr-wide-ident.asm` checks expression parsing for multiple register identifiers and a label in one effective address.

## Important APIs/Data Structures

The fixture encodes `lea edx, [lentry+edx+ecx]` before defining `lentry`.

## Control Flow

Assembly parses a forward label plus two registers in an address expression, resolves `lentry`, and emits the LEA instruction.

## Dependencies

It depends on parser tokenization of identifiers/registers, expression building, forward label resolution, x86 effective address validation, and instruction encoding.

## Integration Points

The fixture tests the boundary between expression identifiers and architecture register recognition.

## Risks

A parser could treat a register as a symbol or fail to handle the forward label combined with two register terms.

## Test and Build Signals

The expected `.hex` output should match a valid LEA encoding after the forward label is resolved.
