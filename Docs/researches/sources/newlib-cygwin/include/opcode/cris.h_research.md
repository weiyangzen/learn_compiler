# Research: sources/newlib-cygwin/include/opcode/cris.h

## Purpose
`cris.h` declares the shared CRIS opcode, register, condition-code, prefix, and disassembly-flag contract used by GNU assembler, disassembler, and debugger code. It does not define the opcode table itself; it names the table shape and constants that the CRIS opcode implementation and consumers must agree on.

## Important APIs/Data Structures
The main data structures are `struct cris_opcode`, `struct cris_spec_reg`, `struct cris_support_reg`, and `struct cris_cond15`. `struct cris_opcode` carries the mnemonic, required-one `match` bits, required-zero `lose` bits, operand-format string, delayed-branch marker, immediate-size rule, applicable CPU version, and a `cris_op_type` classification used by higher-level interpretation. `enum cris_insn_version_usage` gates instructions and special registers by CRIS CPU generation, while `enum cris_imm_oprnd_size_type` describes immediate sizing and `enum cris_op_type` gives GDB/disassembler-oriented operation categories. Extern tables include `cris_opcodes`, `cris_spec_regs`, `cris_support_regs`, `cris_conds15`, and `cris_cc_strings`.

## Control Flow
Consumers match a 16-bit CRIS instruction by scanning `cris_opcodes` and checking `(word & match/lose constraints)` according to each entry's masks. Prefix constants such as `BDAP_QUICK_OPCODE`, `BIAP_OPCODE`, `DIP_OPCODE`, and PC-relative branch/jump encodings let decoders identify multiword addressing forms before interpreting the final operation. Assembly paths use the same table metadata in the opposite direction: mnemonic and operand strings select an entry, version and immediate-size fields validate the instruction, and prefix/opcode constants drive emitted words.

## Dependencies
This header depends only on C preprocessor and C type support, with a compatibility `const` definition for non-ANSI compilers. The actual table storage is external, referenced in comments as `opcodes/cris-opc.c`. Consumers also depend on CRIS-specific assembler/disassembler code to interpret operand strings, version enums, and `CRIS_DIS_FLAG_*` bits.

## Integration Points
`cris_opcodes` is the central integration point between assembler, disassembler, and GDB instruction classification. `cris_spec_regs`, `cris_support_regs`, and `cris_conds15` integrate register parsing/printing and version diagnostics. The `CRIS_DIS_FLAG_*` macros integrate with target-specific fields in `disassemble_info` to represent memory references and computed targets more accurately than generic disassembler instruction types.

## Risks
The CPU-version enum is semantic ABI for table entries; reordering values or broadening version categories can change assembly acceptance and disassembly warnings. `match` and `lose` masks must be kept consistent with prefix constants or decoders may alias instructions. The disassembly flags encode multi-part memory targets with mutually exclusive modifiers, so consumers must combine them carefully. The compatibility `const` macro can also mask const-correctness problems in very old compilation modes.

## Test/Build Signals
Useful build signals are successful compilation of CRIS opcode table providers and all assembler/disassembler users that include this header. Behavioral signals come from CRIS GAS tests for version-gated instructions, special registers, branch/jump prefixes, NOP variants, and memory-reference disassembly. Any table change should be checked by round-tripping representative CRIS assembly through assembler and objdump-style disassembly.
