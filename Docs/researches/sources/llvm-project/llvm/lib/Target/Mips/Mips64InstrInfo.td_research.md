# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips64InstrInfo.td

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips64InstrInfo.td`
- Purpose: TableGen instruction/pattern file for classic MIPS64 (pre-r6 plus ASE-specific extensions visible here), including GPR64 arithmetic, shifts, loads/stores, atomics, control flow, relocations, and assembler pseudos/aliases.
- Important symbols/configuration: 64-bit immediate predicates (`immSExt10_64`, `immZExt16_64`, `immZExt6`), transform nodes (`Log2LO`, `Log2HI`), atomic pseudos (`ATOMIC_*_I64` and `_POSTRA`), accumulator load/store pseudos, and extensive `AdditionalPredicates` controlling microMIPS exclusion and ISA/ASE availability (`ISA_MIPS3`, `ISA_MIPS64R2`, `ASE_CNMIPS`, `PTR_64`, etc.).
- Concrete coverage: `DADDi[u]`, 64-bit setcc/logical ops, 64-bit shifts/rotates, aligned and left/right loads/stores, LL/SC forms, jumps/branches, mult/div with ACC128 pseudos, LO/HI moves, sign-extend-in-register, count-leading, bitfield ops (`DEXT/DINS*`), long-branch pseudos, cnMIPS extras (`BBIT*`, `EXTS*`, `CINS*`, `DMUL`, `POP/DPOP`, `SEQ/SNE`, `SAA`), and many assembler macros/aliases.
- Integration role: bridges LLVM IR/MipsISD nodes to 64-bit encodings, especially constant materialization (`MaterializeImms`), hi/lo relocation handling, wrapper patterns, trunc/extend semantics, and atomic lowering. It also models ABI-sensitive pointer/register width interactions (`PTR_64`, `GPR_64`).
- Risks: there is dense overlap between real instructions, codegen-only pseudos, and assembler-only macros. Several features are ISA-revision-sensitive (`*_NOT_32R6_64R6`, `NotInMicroMips`) and easy to misuse. The trunc/extension patterns encode MIPS sign-extension semantics explicitly; altering them can silently break ABI-correct 32/64-bit interop.
- Study notes: separate “real hardware instruction defs” from alias/macro surface syntax; the latter is large here. The relocation patterns and redundant-sign-extension eliminations are especially relevant to generated code quality.
