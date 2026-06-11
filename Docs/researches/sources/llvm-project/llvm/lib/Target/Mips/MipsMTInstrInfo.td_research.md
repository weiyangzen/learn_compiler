# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMTInstrInfo.td

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMTInstrInfo.td`
Defines MIPS MT ASE instruction metadata in TableGen: encoding classes (`DMT_ENC`, `MFTR_ENC`, `MTTR_ENC`), operand/asm description classes, concrete instructions gated by `ASE_MT`, and asm pseudos/aliases for `mft*`/`mtt*` forms. It depends on shared MIPS TableGen fragments such as `COP0_MFMC0_MT`, register operands like `GPR32Opnd`/`COP0Opnd`, and `NotInMicroMips`; integration-wise this feeds assembler/disassembler/codegen tables, while the visible risk is that microMIPS is explicitly unsupported here and many pseudos have empty patterns, so correctness relies on later alias/pseudo expansion rather than direct instruction selection.
