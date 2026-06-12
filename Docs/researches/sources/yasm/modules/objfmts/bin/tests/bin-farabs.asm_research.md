# Research: sources/yasm/modules/objfmts/bin/tests/bin-farabs.asm

## Purpose
This fixture tests far absolute constants, segment extraction, near/far jump encoding, and absolute labels in flat binary mode.

## Important APIs/Data Structures
Important constructs include `keybuf equ 0040h:001Eh`, `absolute 5000h`, `label`, `section .text`, `absval equ 1000h`, `org 0x100`, `seg` expressions, near/far `jmp` forms, memory references to absolute addresses, and `keybufptr` words holding offset and segment pieces.

## Control Flow
Assembly emits a linear set of register moves, jumps, memory loads, and pointer data. Runtime control is secondary; the test is about how expressions and jump operands encode.

## Dependencies
It depends on x86 16-bit-style far pointer syntax, NASM parser behavior with Yasm extensions, flat binary ORG support, and expression handling for segment:offset values.

## Integration Points
`bin_test.sh` assembles it with `-f bin` and compares to `bin-farabs.hex`.

## Risks
Several comments note syntax differences from NASM. Changes to operand-size inference, far/near classification, or `seg` semantics can alter output or diagnostics.

## Test/Build Signals
Passing output matches `bin-farabs.hex`, confirming far absolute and segment extraction behavior.
