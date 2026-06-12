# Research: sources/newlib-cygwin/include/opcode/np1.h

## Purpose
`np1.h` embeds the Gould NPL opcode table used by GDB disassembly. Unlike many opcode headers, it defines the table directly in the header rather than declaring extern data.

## Important APIs/Data Structures
`struct gld_opcode` contains `name`, `opcode`, `mask`, `args`, and instruction `length`. The header defines `gld_opcodes[]`, `numopcodes`, and `endop`. The table stores up to four bytes of opcode per instruction even though actual instruction length is two or four bytes.

The argument-string grammar includes register fields (`r`, `R`), base registers (`b`, `B`), vector registers (`v`, `V`), optional address/index registers (`A`, `X`), signed immediates and offsets (`I`, `O`, `h`, `d`), and shift counts (`S`); other characters print literally.

## Control Flow
Disassembly scans `gld_opcodes`, applies `mask` to instruction bits, compares against `opcode`, determines length from the table row, and formats operands according to the `args` string. The comments also document assembler-facing ordering requirements: identical mnemonics and same operand-count variants must be consecutive.

## Dependencies
The header has no guard in the inspected file and defines global objects directly. It relies on consumers including it in exactly one translation unit or accepting the resulting definitions in old build patterns.

## Integration Points
It integrates Gould NPL instruction decoding, vector/register/memory operand formatting, and any assembler logic that relies on grouped mnemonic ordering.

## Risks
Direct global definitions in a header can cause duplicate-symbol problems if included from multiple objects. Table ordering is semantically significant. Mask overlap and duplicate-looking opcode values require stable scan order. The embedded operand grammar is informal and must match the disassembler implementation.

## Test/Build Signals
Signals include successful GDB target builds without duplicate symbols, disassembly tests for two- and four-byte instructions, operand-format tests for address/index combinations, and table-order tests for overloaded mnemonics.
