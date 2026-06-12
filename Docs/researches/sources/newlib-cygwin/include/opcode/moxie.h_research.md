# Research: sources/newlib-cygwin/include/opcode/moxie.h

## Purpose
`moxie.h` defines the table-driven decoding interface for the Moxie architecture. It classifies instructions into three encoding forms and names the operand shape attached to each opcode.

## Important APIs/Data Structures
Instruction type constants are grouped by form: `MOXIE_F1_*` for form 1, `MOXIE_F2_*` for form 2, `MOXIE_F3_*` for form 3, plus `MOXIE_BAD`. Form 1 variants include no-argument, register A, A/B register pairs, four-byte immediates, memory addresses, and indirect forms with optional four-byte displacement. Form 2 supports no-argument and A plus 8-bit value. Form 3 supports no-argument and 10-bit PC-relative operands.

`moxie_opc_info_t` stores a `short opcode`, an unsigned instruction type, and a `name`. Extern tables are split by form: `moxie_form1_opc_info[128]`, `moxie_form2_opc_info[4]`, and `moxie_form3_opc_info[16]`.

## Control Flow
Consumers first identify the instruction form, index the corresponding table, then parse or print operands according to `itype`. Assembly and disassembly share the same shape constants so that byte-stream interpretation and textual operand syntax remain aligned.

## Dependencies
The header has no include guard in the inspected file and depends on external table definitions. It uses only basic C types and function-independent data declarations.

## Integration Points
It integrates Moxie disassembly, GAS operand parsing, PC-relative branch handling, immediate-width handling, and memory addressing syntax.

## Risks
The table sizes are fixed by encoding form; out-of-range form decoding would index invalid data if not checked by consumers. The `itype` values encode both form and operand syntax, so adding a form or operand kind requires coordinated assembler/disassembler updates.

## Test/Build Signals
Signals include Moxie target builds, decode tests for all three forms, four-byte immediate/address assembly tests, indirect addressing tests, and branch displacement round trips.
