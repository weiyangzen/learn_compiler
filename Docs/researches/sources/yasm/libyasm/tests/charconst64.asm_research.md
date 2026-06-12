# Research: sources/yasm/libyasm/tests/charconst64.asm

## Purpose

`charconst64.asm` checks 64-bit instruction encoding with an eight-character constant immediate.

## Important APIs/Data Structures

The fixture uses `[bits 64]`, register `rax`, and the character constant `'12345678'`.

## Control Flow

Assembly switches to 64-bit mode and encodes `mov rax, imm64` where the immediate is built from the character constant bytes.

## Dependencies

It depends on parser bitness directives, x86-64 instruction selection, character-constant parsing, integer width handling, and binary output.

## Integration Points

The fixture is run by `libyasm_test.sh` and compared against an expected `.hex` file.

## Risks

Character constants are sensitive to byte order and width truncation/extension. A bug could encode a 32-bit immediate or reverse bytes.

## Test and Build Signals

The expected signal is a matching hex output for the 64-bit move instruction with the full eight-byte immediate.
