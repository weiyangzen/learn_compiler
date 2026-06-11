# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrInfo.td

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrInfo.td`
- Purpose: TableGen definition hub for microMIPS instruction operands, instruction classes, concrete opcodes, selection patterns, and asm aliases.
- Important symbols/configuration: custom operand/asm classes such as `mem_mm_*`, `brtarget*_mm`, `reglist/reglist16`; reusable instruction classes like `LoadMM16`, `CompactBranchMM`, `JumpLinkMM`, `StoreMultMM16`; heavy use of predicates such as `ISA_MICROMIPS`, `ISA_MICROMIPS32_NOT_MIPS32R6`, `ASE_EVA`, `ASE_VIRT`, `RelocPIC`.
- Dependencies: relies on many encoder/decoder/parser hooks implemented elsewhere (`getMemEncoding...`, `DecodeMem...`, `parseMemOperand`, `printMemOperand`), shared MIPS TableGen classes (`InstSE`, `MicroMipsInst16`, `ArithLogicR`, `SetCC_I`, `MipsPat`, `WrapperPat`, etc.), and register classes like `GPR32Opnd`, `GPRMM16Opnd`.
- Integration role: this file is the executable spec for microMIPS MC/codegen behavior: it defines encodings, asm syntax, ISel patterns, pseudo lowering hooks, and aliasing for both 16-bit and 32-bit microMIPS forms.
- Risks: correctness depends on tight coupling with C++ encoder/decoder helpers and exact immediate constraints; many forms are feature-gated, so predicate mistakes can silently expose wrong encodings; `Reduce`-style consumers depend on specific opcodes existing here; duplicated `MovzPats`/`MovnPats` blocks are visible and worth checking for intentional duplication versus maintenance drift.
- Study notes: start from operand classes and immediate leaves, then the reusable instruction templates, then concrete `def`s, then the bottom-of-file `MipsPat`/alias section to understand how IR and asm map onto microMIPS instructions.
