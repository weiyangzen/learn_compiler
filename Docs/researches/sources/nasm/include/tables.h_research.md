# Research: sources/nasm/include/tables.h

## Purpose
`tables.h` declares generated lookup tables for instruction names, register names, register operand flags, and register encoded values.

## Important APIs/Data Structures
- `nasm_insn_names[]` maps opcode enums to mnemonic strings.
- `nasm_reg_names[]` maps register enum offsets to names.
- `opflags_t` and `decoflags_t` typedefs define operand/decorator flag widths.
- `nasm_reg_flags[]` maps register enums to operand classification flags.
- `nasm_regvals[]` maps register enums to encoded register numbers.

## Control Flow
The header has no runtime logic. Consumers index generated arrays using opcode or register enum values.

## Dependencies
It includes `compiler.h` and `insnsi.h` for enum opcode declarations.

## Integration Points
`disasm.c` uses instruction names for formatted mnemonics, register names for operands, and register flags to validate decoded operands. `opflags.h` depends on the `opflags_t` typedef and generated register flags.

## Risks
Array order and enum values must match generated headers exactly. Bounds errors are possible if consumers use non-register enums without checking `is_register()`.

## Test/Build Signals
Generated table consistency is validated by compiling all consumers and by tests that format every known instruction/register name and classify representative registers.
