# Research: sources/valgrind/none/tests/s390x/disasm-test/opcode.c

## Purpose
`opcode.c` is the central opcode specification catalog for the s390x disassembly test generator. It lists supported instruction mnemonics and operand forms, then parses each textual specification into structured metadata used by the disasm-test tooling.

## Important APIs/Data Structures
The public entry points are `get_opcode_by_name`, `get_opcode_by_index`, `release_opcode`, and `run_unit_tests`. The important structures are `opcode` and `opnd` from the local disasm-test headers, with operand kinds such as GPR, FPR, VR, AR, mask, integer, PC-relative, and displacement/base/index forms. `opcodes[]` and `num_opcodes` define the authoritative supported instruction set.

## Control Flow
Lookup functions select a spec string, then `parse_opcode` copies it, extracts the mnemonic, strips spaces from operands, splits operands while respecting parentheses and braces, parses each operand with `get_operand`, and counts generated fields. Operand parsing branches into register, mask, displacement, or explicitly typed integer paths. Set/range parsing expands `{...}` constraints into allocated value arrays.

## Dependencies
It depends on standard C parsing helpers plus local allocation/error helpers from `main.h`. It also relies on local enum and structure definitions for operand kinds.

## Integration Points
Generator and verifier code call this file to discover legal operand shapes, allowed values, and field counts. The opcode list aligns with the s390x Principles of Operation chapters and with VEX-supported disassembly behavior.

## Risks
The parser is string-format sensitive: malformed specs can silently alter test coverage if they parse as a different operand shape. Register-pair and vector constraints that cannot be expressed are omitted, so the list is not a complete architecture database.

## Test/Build Signals
`run_unit_tests` exercises valid and invalid operand syntax. Successful builds require the local disasm-test headers and helper functions; meaningful runtime signal is absence of parser `error` output and successful downstream generation/verification.
