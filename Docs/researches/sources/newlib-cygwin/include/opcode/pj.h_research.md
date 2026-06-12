# Research: sources/newlib-cygwin/include/opcode/pj.h

## Purpose
`pj.h` defines operand-attribute encodings and opcode table entries for picoJava instruction decoding. It is a compact interface for assembler and disassembler code to understand instruction lengths, argument sizes, signedness, and PC-relative properties.

## Important APIs/Data Structures
Operand descriptors `O_N`, `O_16`, `O_U16`, `O_R16`, `O_8`, `O_U8`, `O_R8`, `O_R32`, and `O_32` pack relocation class, byte size, PC-relative flag, and unsigned flag into small integers. Accessor macros `ASIZE`, `PCREL`, and `UNS` decode those attributes.

`pj_opc_info_t` stores `opcode`, optional `opcode_next`, instruction `len`, up to two argument descriptors, and a union that is either a mnemonic name or a formatting/handler function pointer.

## Control Flow
Consumers decode the opcode byte(s), use `opcode_next` for multi-byte forms, inspect `arg[]` to fetch and sign/relocate immediate operands, and either print the static `name` or invoke the handler function from the union for special cases.

## Dependencies
The inspected header is self-contained and has no guard. It depends on external opcode tables and on consumers knowing which union member is valid for each row.

## Integration Points
It integrates picoJava disassembly, assembly operand sizing, PC-relative relocation treatment, unsigned immediate printing, and special formatting callbacks.

## Risks
Packed attribute constants are terse and can be misread when adding operand forms. The union requires an out-of-band convention to distinguish string names from functions. Lack of a guard can cause repeated type definitions if included improperly.

## Test/Build Signals
Signals include picoJava assembler/disassembler builds, argument-size tests for 8/16/32-bit operands, PC-relative relocation tests, unsigned immediate tests, and callback-form opcode tests.
