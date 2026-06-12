# Research: sources/newlib-cygwin/include/opcode/mips.h

## Purpose
`mips.h` is the shared opcode/operand contract for MIPS support in GDB, GAS, and binutils. It defines bit masks, shift counts, operand models, opcode table entries, ISA/ASE membership flags, CPU identifiers, MIPS16 fields, and microMIPS fields used by assemblers and disassemblers to encode, decode, select, and print instructions.

## Important APIs/Data Structures
The core operand hierarchy starts with `struct mips_operand`, tagged by `enum mips_operand_type`, and is specialized by integer, mapped integer, MSB, register, register-pair, and PC-relative operand structs. Register classes are modeled by `enum mips_reg_operand_type`. `struct mips_opcode` carries mnemonic, argument grammar, `match`, `mask`, `pinfo`, `pinfo2`, `membership`, `ase`, and `exclusions`.

Inline helpers include `mips_optional_operand_p`, `mips_insert_operand`, `mips_extract_operand`, `mips_signed_operand`, `mips_decode_int_operand`, `mips_int_operand_min/max`, `mips_decode_reg_operand`, `mips_decode_pcrel_operand`, `cpu_is_member`, and `opcode_is_member`. Extern APIs expose `decode_mips_operand`, `decode_mips16_operand`, `decode_micromips_operand`, `mips_builtin_opcodes`, mutable `mips_opcodes`, `mips16_opcodes`, and `micromips_opcodes`.

## Control Flow
Consumers decode by matching instruction bits against `struct mips_opcode.match` and `.mask`, then interpret the `.args` string through the operand decoders. Assembly starts from `match`, inserts operands with field masks, and handles macros via the large macro enum where `pinfo == INSN_MACRO`. Availability flows through `opcode_is_member`: exclusion CPU checks, ISA compatibility through `mips_isa_table`, ASE masks, and CPU-specific membership.

## Dependencies
The header includes `bfd.h` for `bfd_boolean`, `bfd_vma`, and `FALSE/TRUE` style types. It depends on opcode tables and operand objects defined elsewhere in libopcodes/binutils, while keeping the argument-character contract local.

## Integration Points
This is a central integration point for GAS parsing, GDB/binutils disassembly, MIPS BFD machine selection, macro expansion, MIPS16 handling, microMIPS handling, ASE gating, and CPU extension support. Comments explicitly require CPU values to stay synchronized with BFD architecture tables.

## Risks
The field-mask contract is dense and easy to break: every `OP_*` field has a corresponding `MICROMIPSOP_*` placeholder or real definition. Argument-character semantics are overloaded, and ordering of overloaded opcode table entries matters for assembler disambiguation. Inline shifts use `1 << operand->size`, so invalid sizes can produce undefined behavior. ISA, ASE, CPU, and exclusion masks must not drift from table data or BFD.

## Test/Build Signals
Useful signals are successful builds of MIPS GAS, GDB disassembly, and libopcodes; assembler/disassembler round trips for base MIPS, MIPS16, and microMIPS; macro expansion tests; CPU/ASE availability tests; and BFD machine-selection tests for the listed CPU constants.
