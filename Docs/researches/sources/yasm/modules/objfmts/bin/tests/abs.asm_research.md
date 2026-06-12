# Research: sources/yasm/modules/objfmts/bin/tests/abs.asm

## Purpose
This fixture tests binary output for an absolute section address and use of an absolute symbol in emitted data.

## Important APIs/Data Structures
Assembler constructs are `[absolute 0f0000000h]`, label `foo`, `resb 1`, `[section .data]`, `bar dd foo`, and `baz db (foo>>24)`.

## Control Flow
There is no executable flow. Assembly first defines `foo` in an absolute address space, then emits data records referencing `foo` directly and via a right shift.

## Dependencies
It depends on NASM-compatible absolute-section syntax, expression evaluation, and flat binary output's ability to fold absolute symbols into data bytes.

## Integration Points
`bin_test.sh` assembles this fixture with `-f bin` and compares against `abs.hex`.

## Risks
The high absolute address stresses integer sizing and expression shifting. Incorrect treatment of absolute sections could create relocations, unsupported external-like references, or wrong endian output.

## Test/Build Signals
A passing test emits the expected dword value for `foo` and the expected high-byte expression in `abs.hex`.
