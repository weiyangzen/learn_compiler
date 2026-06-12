# Research: sources/newlib-cygwin/include/opcode/vax.h

## Purpose
Provides the VAX opcode table used by GAS and GDB-style disassembly/assembly consumers. It maps lowercase mnemonic strings to operand-format descriptors and numeric opcode values, including one-byte opcodes and extended opcodes with `0xfd`/`0xff` suffix encodings.

## Important APIs/Data Structures
`struct vot_wot` stores `args` and `code`; `struct vot` stores mnemonic `name` plus `detail`. `votstrs[]` is a static const table terminated by an empty mnemonic. Compatibility macros (`vot_how`, `vot_code`, `vot_name`) preserve older field names.

## Control Flow
There is no executable logic. Consumers linearly or otherwise search `votstrs[]`, stop at the empty sentinel, parse `args` character pairs as operand access/type descriptors, and emit or decode `code`.

## Dependencies
Only depends on the optional `vax_opcodeT` macro, defaulting to `int`. The table is self-contained and does not include other headers.

## Integration Points
Integrated by VAX assembler/disassembler code in opcode and simulator tooling. The operand strings are an implicit contract with operand parsers; duplicate opcodes intentionally represent aliases such as condition-code synonyms.

## Risks
The table is static in a header, so every including translation unit gets a private copy. Operand descriptor typos or alias ordering changes can alter assembly matching. Extended opcode byte order is encoded as integer constants and must match consumer expectations.

## Test/Build Signals
Validation comes from VAX assembler/disassembler tests, opcode round trips, and successful builds of targets that include this header. Boundary tests should cover aliases, sentinel handling, and extended floating-point opcodes.
