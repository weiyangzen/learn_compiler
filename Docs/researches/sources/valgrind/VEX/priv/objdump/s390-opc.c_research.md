# Research: sources/valgrind/VEX/priv/objdump/s390-opc.c

## Purpose
`objdump/s390-opc.c` provides the S390 operand table, opcode-format macros, opcode format templates, and inclusion point for the generated opcode table used by the embedded S390 disassembler.

## Important APIs/Data Structures
- `s390_operands[]` maps operand-code indexes to bit width, bit shift, and operand flags for GPR, FPR, vector, access/control register, displacement, length, signed, unsigned, and PC-relative operands.
- Operand index macros such as `R_8`, `B_16`, `D20_20`, `I16_16`, `U32_16`, and `J32_16` are used by instruction format macros.
- `OP8`, `OP16`, `OP32`, and `OP48` build six-byte opcode byte arrays.
- `INSTR_*` and `MASK_*` macros describe S390 instruction formats and masks.
- `s390_opformats[]` and `s390_num_opformats` define `.insn` pseudo-mnemonic format templates.
- `#include "s390-opc.tab"` brings in the main `s390_opcodes[]` and `s390_num_opcodes` table.

## Control Flow
This file is almost entirely constant data and macro expansion. Compile-time static assertions verify operand table indexing. At runtime, `s390-dis.c` indexes `s390_operands` and scans the opcode table generated through the included tab file.

## Dependencies
The file depends on `stubs.h` for reduced binutils types/macros and `s390.h` for `struct s390_operand`, `struct s390_opcode`, CPU/mode enums, and flag definitions. It also depends on the adjacent generated `s390-opc.tab` file being present.

## Integration Points
`s390-dis.c` consumes all exported tables to match and print S390 instructions. `s390.h` declares the exported symbols. The table data is upstream-derived and is the bridge between binary encodings and mnemonic/operand formatting in VEX's S390 diagnostics.

## Risks
Opcode and mask data must remain sorted by major opcode as expected by `disassemble_init_s390`; otherwise the first-byte index can skip matches. Operand index macros are positional, so inserting an operand requires updating dependent indexes and assertions. The file's correctness depends on `s390-opc.tab`, which is included but not listed separately in this work item. Upstream syncs may introduce operand flags or formats unsupported by the reduced disassembler.

## Test/Build Signals
Build signals include static assertion success and availability of `s390-opc.tab`. Runtime signals include known opcode bytes resolving to expected mnemonics, vector register RXB bit extraction matching expected register numbers, optional operands omitted where appropriate, and `.insn` format templates remaining consistent with operand/mask definitions.
