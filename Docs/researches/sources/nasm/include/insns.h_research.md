# Research: sources/nasm/include/insns.h

## Purpose
`insns.h` declares NASM's generated instruction-template interface for both assembler and disassembler consumers.

## Important APIs/Data Structures
- `struct itemplate` describes one instruction form: opcode enum, operand count, operand opflags, decorator flags, encoded bytecode pointer, instruction-flag index, and source line metadata.
- `itemp_has()` tests a generated instruction flag for a template.
- `struct itemplate_list` groups templates for assembler lookup.
- Generated globals include `nasm_instructions[]`, `ndisasm_itable[]`, and `nasm_bytecodes[]`.

## Control Flow
The header has only inline flag testing. Runtime control flow happens in assembler matching and disassembler template interpretation using the declared tables.

## Dependencies
It includes `nasm.h`, `tokens.h`, and `iflag.h`, exposing opcode, operand, token, and generated flag types.

## Integration Points
`disasm.c` walks `ndisasm_itable` and interprets `itemplate.code`; assembler parser/matcher code uses `nasm_instructions`. The instruction generation pipeline must produce matching `insnsi.h`, flags, bytecodes, and table objects.

## Risks
`struct itemplate` layout is a contract with generated C tables. Any mismatch between bytecode meanings, operand flags, decorators, and `iflag_idx` produces decode or assembly errors. Circular inclusion through `nasm.h` requires include guards to remain stable.

## Test/Build Signals
Regenerating instruction tables and compiling all consumers is the first signal. Instruction round-trip tests and disassembler coverage across opcode maps validate table consistency.
