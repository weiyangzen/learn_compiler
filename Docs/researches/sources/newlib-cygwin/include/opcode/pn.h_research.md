# Research: sources/newlib-cygwin/include/opcode/pn.h

## Purpose
`pn.h` embeds the Gould PN/PowerNode opcode table for GDB disassembly. It defines the same broad `gld_opcode` shape as the NPL header but with PN-specific instruction rows and encodings.

## Important APIs/Data Structures
`struct gld_opcode` contains `name`, `opcode`, `mask`, `args`, and instruction `length`. The header directly defines `gld_opcodes[]`, `numopcodes`, and `endop`. Table rows carry two- or four-byte lengths while storing four bytes of opcode/mask data.

The operand grammar covers register fields (`r`, `R`), base registers (`b`, `B`), vector registers (`v`, `V`), optional address and index registers (`A`, `X`), immediates and offsets (`I`, `O`, `h`, `d`), and shift counts (`S`). Other characters are emitted literally.

## Control Flow
Disassembly scans the embedded table, checks `(instruction & mask) == opcode`, uses `length` to advance the instruction stream, and prints operands according to `args`. Comments require rows for the same mnemonic and same operand count to remain consecutive for assembler use.

## Dependencies
The inspected header has no include guard and defines global data directly. It depends on only one translation unit including it or on legacy build expectations that tolerate header-defined objects.

## Integration Points
It integrates PN disassembly, optional address/index operand printing, branch/call decoding, memory and arithmetic instruction formatting, and any assembler mnemonic grouping behavior.

## Risks
Direct definitions in a header can produce duplicate symbols. Table ordering is significant. Some entries contain subtle or possibly historical operand-string inconsistencies, so parser and disassembler tests must cover real table rows rather than just the grammar comments.

## Test/Build Signals
Signals include successful PN/GDB target builds, duplicate-symbol detection, disassembly tests for two- and four-byte forms, branch/call formatting, and grouped mnemonic lookup tests.
