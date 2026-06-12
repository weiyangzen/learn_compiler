# Research: sources/newlib-cygwin/include/opcode/nios2.h

## Purpose
`nios2.h` is the shared Nios II opcode, register, field-mask, and lookup contract for GAS and GDB disassembly. It defines instruction formats, overflow categories, macro flags, field access macros, opcode match/mask constants, register tables, and opcode lookup APIs.

## Important APIs/Data Structures
`enum overflow_type` names overflow diagnostics for calls, branches, offsets, signed/unsigned immediates, custom opcodes, and no-overflow cases. `struct nios2_opcode` holds mnemonic, argument grammar, test grammar, argument count, `match`, `mask`, `pinfo`, and overflow message category. `struct nios2_reg` maps register names to indices.

Macros include `GET_INSN_FIELD`, `SET_INSN_FIELD`, `IW_*` field definitions, `OP_MASK_*`/`OP_SH_*` for I/R/J/control/custom fields, OP and OPX opcode values, `OP_MATCH_*`, unusual masks for special instructions, and `GET_IW_*` helpers. Extern tables include built-in and mutable opcode/register arrays, counts, and `nios2_find_opcode_hash`.

## Control Flow
Assembly parses the `args` grammar, validates overflow with the row's `overflow_msg`, starts from `match`, and writes fields through mask/shift macros. Disassembly uses `mask` and `match`, decodes fields with `GET_IW_*`, and skips or specially handles macro rows marked by `NIOS2_INSN_MACRO`.

## Dependencies
The header includes `bfd.h`. Concrete opcode/register tables and the hash lookup function are provided elsewhere. `NUMOPCODES` and `NUMREGISTERS` expose mutable table counts for machine-independent consumers.

## Integration Points
It integrates Nios II GAS, GDB disassembly, custom instruction encoding, register-name lookup, relaxation for branches/calls, macro expansion, and diagnostic selection for relocation overflows.

## Risks
Macro and real instruction flags share `pinfo`, so masks must be checked carefully. Some masks intentionally deviate from the regular field union. Mutable global opcode/register pointers allow extensions but require initialization ordering. `NUMREGISTERS` includes a trailing semicolon in its macro definition, which consumers must tolerate.

## Test/Build Signals
Signals include Nios II assembler/disassembler builds, opcode hash lookup tests, custom instruction encoding tests, macro tests for `mov/movi/movia`, overflow diagnostics, and round trips for I/R/J/control formats.
