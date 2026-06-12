# Research: sources/newlib-cygwin/include/opcode/tic54x.h

## Purpose

`tic54x.h` defines the public opcode-table interface for the TI TMS320C54X target. Unlike `tic30.h` and `tic4x.h`, this header mostly declares external tables and helper functions rather than embedding the full opcode table. It also centralizes operand-type enums, instruction-template structure layout, decode helper macros, and instruction flag meanings.

## Important APIs/Data Structures

`symbol` is a name/value pair used for registers, memory-mapped registers, condition codes, status bits, and miscellaneous symbol tables. `enum optype` defines operand kinds, with `OPT` marking optional operands and `OPTYPE(X)` removing that optional bit. Operand kinds cover memory spaces (`OP_Xmem`, `OP_Ymem`, `OP_pmad`, `OP_dmad`, `OP_Smem`, `OP_Lmem`), memory-mapped registers (`OP_MMR`, `OP_MMRX`, `OP_MMRY`), accumulators and register fields, shift/immediate forms, condition codes, status bits, and literal tokens.

`insn_template` describes one instruction: mnemonic, word size, minimum and maximum operand count, primary opcode and mask, up to four operand types, flags, optional extended opcode/mask, parallel mnemonic, and parallel operand types. Helper macros decode operand fields from an opcode word, such as `INDIRECT`, `MOD`, `ARF`, `SRC`, `DST`, `SHIFT`, `XMEM`, `YMEM`, `CC3`, `MMR`, `MMRX`, and `MMRY`.

Branch/control flags include `B_NEXT`, `B_BRANCH`, `B_RET`, `B_BACC`, `B_REPEAT`, masked by `FL_BMASK`. Other flags mark delay slots, extended two-word instructions, far addressing, LP-only instructions, no-repeat restrictions, Smem reads, and parallel instructions.

## Control Flow

There is no direct implementation control flow. Runtime control is external: consumers use the declared `tic54x_optab[]`, `tic54x_paroptab[]`, symbol tables, and `tic54x_get_insn(...)` to identify, encode, decode, and disassemble C54X instructions. The helper macros provide low-level field extraction for those consumers.

## Dependencies

The header depends on `bfd_vma` and `struct disassemble_info` from binutils/GDB disassembly infrastructure. It declares external objects `tic54x_unknown_opcode`, `tic54x_optab`, `tic54x_paroptab`, `mmregs`, `regs`, condition-code tables, status bits, and `misc_symbols`; their definitions must be supplied by corresponding opcode/disassembler source files. It has an include guard `_opcode_tic54x_h_`.

## Integration Points

The main integration point is `tic54x_get_insn(struct disassemble_info *, bfd_vma, unsigned short, int *)`, which likely returns a matching instruction template for disassembly at an address and opcode word. The `insn_template` fields align assembler parsing, disassembly formatting, branch-flow classification, and parallel instruction handling. External symbol arrays provide shared lookup tables for register and condition names.

## Risks

Several decode macros assume a specific 16-bit opcode layout and can be misused on extended opcodes without checking `FL_EXT` or `opcode2`. `SHIFT(OP)` performs signed interpretation by subtracting 32 when bit 4 is set; callers must use it only for the documented operand kind. The optional operand marker shares the high bit of `enum optype`, so consumers must consistently apply `OPTYPE`. The header declares `bfd_vma` without including its defining header, so include order matters.

## Test/Build Signals

Build signals include successful compilation and linkage against definitions for all declared opcode and symbol tables. Functional tests should exercise `tic54x_get_insn`, normal and parallel templates, optional operands, two-word instructions, delay-slot and branch classification flags, memory operand decoding, accumulator source/destination bits, and all condition-code table families. Link tests are useful because this header is declaration-heavy and failures will appear as missing external definitions.
