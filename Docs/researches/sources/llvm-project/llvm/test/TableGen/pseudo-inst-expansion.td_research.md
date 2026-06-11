# Research: sources/llvm-project/llvm/test/TableGen/pseudo-inst-expansion.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/pseudo-inst-expansion.td`
Purpose: checks pseudo-instruction lowering metadata generation, specifically expansion of a pseudo into a real instruction with an immediate sysreg encoding. Key symbols are `SysReg`, `Pseudo`, `INSTR`, `PSEUDO`, and `PseudoInstExpansion<(INSTR GPR:$rd, SR.Encoding)>`; dependency is `llvm/Target/Target.td`. Risks/study notes: confirms constant materialization into `MCOperand::createImm(3855)`, so changes in bit encoding or pseudo-expansion emission would be caught.
