# Research: sources/newlib-cygwin/include/opcode/crx.h

## Purpose
`crx.h` defines the CRX opcode-table interface, register and operand enums, instruction attribute bits, assembler working structures, and extern declarations for CRX instruction/register/trap tables. It is a shared contract for CRX GAS, GDB, and binutils opcode code.

## Important APIs/Data Structures
The enum types `reg`, `copreg`, `reg_type`, `argtype`, and `operand_type` define stable indices and operand categories; comments explicitly require register enum order to match `crx_regtab` and `crx_copregtab`. `inst` describes each instruction with mnemonic, word size, fixed match prefix, match width, flags, and up to `MAX_OPERANDS` operand descriptors. `argument` and `ins` are assembler-side parsed operand containers, with `TC_CRX` adding `expressionS` and `bfd_reloc_code_real_type` fields. `operand_entry`, `trap_entry`, and `reg_entry` describe predefined operand forms, traps, and named registers. Extern tables include `crx_instruction`, `crx_optab`, `crx_regtab`, `crx_copregtab`, `crx_traps`, `cst4_map`, `no_op_insn`, and the current `instruction` pointer.

## Control Flow
Assembly parses operands into an `ins`, selects an `inst` from `crx_instruction`, checks instruction type and attributes with macros such as `IS_INSN_TYPE`, `IS_INSN_MNEMONIC`, and `INST_HAS_REG_LIST`, then uses `operand_desc` and `operand_entry` metadata to validate and encode each operand. Disassembly matches fixed instruction prefixes using `match` and `match_bits`, then decodes operands based on the same operand descriptors. Attribute bits control special paths such as reversed operand matching, relaxable branches, cst4/dispu4 maps, user-register selection, and register-list syntax.

## Dependencies
The base header is self-contained C, but assembler-only `TC_CRX` fields require GAS/BFD types `expressionS` and `bfd_reloc_code_real_type` to be visible. The helper macro `IS_INSN_MNEMONIC` calls `strcmp`, so C files using it need the normal string declaration context. Table definitions live outside this header and must preserve enum ordering and table counts.

## Integration Points
CRX assembler code integrates through `ins`, `argument`, `instruction`, operand flags, and relocation fields. Disassembler code integrates through `inst.match`, `match_bits`, operand descriptors, and register/trap lookup tables. The `NUMOPCODES`, `NUMREGS`, `NUMCOPREGS`, and `NUMTRAPS` aliases expose table sizes under legacy macro names expected by older target code.

## Risks
Register enum order is a hard compatibility point with table definitions; inserting values in the wrong place silently corrupts register names and encodings. Instruction flags share one bitfield for type, syntax, encoding, relaxation, and validation constraints, so new flags must not overlap `CRX_INS_MASK` or existing attributes. The global `instruction` pointer makes helper macros context-sensitive and unsafe outside the active assembly/disassembly operation. `MAX_INST_LEN` and `MAX_OPERANDS` are fixed limits that can truncate assumptions if instruction syntax expands.

## Test/Build Signals
Build signals include successful CRX assembler builds with and without `TC_CRX` and successful linkage against all extern tables. Behavioral signals include tests for register order, coprocessor register names, cst4 and dispu4 mapped operands, relaxable branches, no-operand instructions, trap names, and register-list instructions. Disassembly tests should cover reversed load/store matching and non-consecutive format flags `FMT_1` through `FMT_5`.
