# Research: sources/nasm/travis/test/apx-shifts.asm

## Purpose
This fixture validates APX promoted encodings for rotate and shift instructions. It covers legacy controls and APX variants for `rcl`, `rcr`, `rol`, `ror`, `rorx`, `sar`, `shl`, `shr`, `sarx`, `shlx`, `shrx`, `shld`, and `shrd`.

## Important APIs/Data Structures
The `%macro testcase 2` macro is again the dual representation: source instruction under `SRC`, expected byte stream under `BIN`. The rows encode operand-width matrices, shift counts of `1`, `cl`, and immediates, extended memory bases such as `[r26]`, NDD forms such as `rcl r25b, byte [r26], 1`, and no-flags modifiers such as `{nf}`.

## Control Flow
The file is organized by instruction family. It begins with rotate instructions, then BMI-style `rorx`, arithmetic/logical shifts, variable shifts, and double-precision shifts. Each family compares legacy encodings with implicit APX encodings through EGPRs, REX2, EVEX NDD, or NF modifiers.

## Dependencies
The fixture depends on NASM 64-bit mode, APX/REX2 register encoding, EVEX NDD support, APX NF syntax, and correct legacy shift opcode selection. There are no external includes.

## Integration Points
The paired JSON descriptor makes this the `apx-shifts` binary test. It is a high-value integration point for instruction-table promotion rules because many mnemonics retain legacy syntax while gaining APX encodings only through operands or modifiers.

## Risks
Shift instructions have compact opcode maps where count source and operand size change only one or two bytes. This makes stale byte literals, incorrect operand-size prefixes, and REX2 versus EVEX selection easy to miss. `shld` and `shrd` are especially sensitive because their source, destination, and count operands have different encoding roles.

## Test/Build Signals
The key signal is binary equality between source and byte-reference modes at `-O0`. Failures isolate regressions in APX promotion, EGPR addressing, NF/NDD handling, or shift-count encoding.
