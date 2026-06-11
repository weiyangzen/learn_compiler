# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips32r6InstrInfo.td

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips32r6InstrInfo.td`
- Purpose: full instruction-definition layer for MIPS32r6, built on `Mips32r6InstrFormats.td`. It defines operands, encoding/description pairings, real instructions, aliases, pseudos, and instruction-selection patterns.
- Important symbols/configuration: custom operands `brtarget21`, `brtarget26`, `jmpoffset16`, `calloffset16`; encoding classes like `BEQC_ENC`, `JIALC_ENC`, `LL_R6_ENC`; description bases for PC-relative, compact branch, divide/mod, select, cache/cop2 load-store, LL/SC, CRC, GINV, and FP compare families. Extensive `AdditionalPredicates` gates instructions for `NotInMicroMips`, `ISA_MIPS32R6`, `HARDFLOAT`, `ASE_CRC`, `ASE_GINV`, `UseCompactBranches`, etc.
- Integration role: central source for the MIPS32r6 ISA model used by assembler/disassembler, codegen legality, scheduling metadata, pseudo expansion, and DAG pattern matching. `R6MMR6Rel` + `MipsR6Arch` support relations with microMIPS r6 forms.
- Pattern highlights: floating compare multiclass `CMP_CC_M`; integer select lowering via `SELEQZ`/`SELNEZ`; `fmin/fmax` and `fcanonicalize` mappings; `is_fpclass` lowering through `CLASS_S/D` and `to_fclass_mask`; compact-branch combining patterns under `UseCompactBranches`; tail-call and indirect-branch pseudos for r6.
- Risks: many instructions redefine branch/call semantics compared with earlier MIPS revisions; correctness depends on predicate gating to avoid illegal emission in microMIPS or MIPS16. Divide/mod instructions are marked `usesCustomInserter` because zero-trap handling is external. Some aliases intentionally rewrite legacy mnemonics (`jr`, `jalrc`, `lapc`) to new r6 encodings, so assembler compatibility depends on these mappings being precise.
