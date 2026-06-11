# Research: sources/llvm-project/llvm/test/MC/X86/SVM-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SVM-64.s`
- Purpose: 64-bit SVM encoding test.
- Important coverage: same instruction set as the 32-bit file, but with `%rax` where applicable for operand spelling.
- Configuration/details: confirms these opcodes are mode-stable and that explicit operand spellings do not alter encoding.
- Dependencies: parser/matcher tables for AMD SVM instructions.
- Integration role: ensures 64-bit syntax remains accepted for virtualization instructions whose encodings are largely fixed and operand-light.
- Risks/study notes: very small test surface; mostly guards mnemonic availability and fixed opcode stability.
