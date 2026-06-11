# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoC.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoC.td`

Compressed-instruction (`Zca` plus `Zcf`/`Zcd`) TableGen file. It defines compressed immediates/operands, 16-bit instruction encodings, assembler aliases, `.insn` compressed directive forms, and the compression patterns used by the compression backend.

Important symbols/configuration:
- Specialized compressed immediates are central: `uimmlog2xlennonzero`, `simm6`, `simm6nonzero`, `c_lui_imm`, `uimm7_lsb00`, `uimm8_lsb000`, `bare_simm9_lsb0`, `uimm10_lsb00nonzero`, `simm10_lsb0000nonzero`, `bare_simm12_lsb0`.
- Instruction templates (`CStackLoad`, `CStackStore`, `CLoad_ri`, `CStore_rri`, `Bcz`, `Shift_right`, `CA_ALU`) encapsulate 16-bit quadrant-specific layouts.
- Main instruction set includes compressed integer core ops, stack loads/stores, compressed branches/jumps, and RV64-only `C_LD`/`C_SD`/`C_ADDIW`/`C_SUBW`/`C_ADDW`.
- Separate blocks add floating compressed instructions for `Zcf` and `Zcd`.

Dependencies/integration:
- Built directly on base file operands/classes like `RISCVOp`, `SImmAsmOperand`, `BareSImmNLsb0AsmOperand`, `Load_ri`-compatible register classes, and predicates such as `HasStdExtZca`.
- `.insn_c*` aliases parallel the non-compressed `.insn` support from the base file.
- `CompressPat` rules are ordered to match the ISA manual listing and feed the compression backend, not normal SelectionDAG lowering.

Risks:
- Immediate encodings are highly bit-fragmented; changing operand predicates or bit assignments can easily desynchronize parser, encoder, decoder, and compression legality.
- Many patterns are marked `isCompressOnly`; these exist purely to help compression and can be surprising if reused carelessly.
- RV32/RV64 and Zca/Zcf/Zcd gating is dense; compressed FP availability is especially easy to misread.

Study notes:
- The bottom half is as important as the instruction defs: `CompressPat` rules document exactly which 32-bit forms LLVM expects to fold into 16-bit encodings.
- The file distinguishes parser-visible alternates (`PseudoC_ADDI_NOP`, legacy `c.slli64` aliases, hint mnemonics) from actual compressed opcodes.
- Compressed branch/jump immediates use separate operand types from base ISA branches; do not assume reuse.
