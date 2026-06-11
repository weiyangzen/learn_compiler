# Research: sources/llvm-project/llvm/test/MC/X86/SVM-32.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SVM-32.s`
- Purpose: 32-bit encoding test for AMD SVM virtualization instructions.
- Important coverage: `clgi`, `invlpga`, `skinit`, `stgi`, `vmload`, `vmmcall`, `vmrun`, `vmsave`, with both explicit and omitted operand spellings where accepted.
- Configuration/details: all encodings are fixed short opcodes in the `0f 01 d8`-`df` range; the file also checks that some operands are syntactic sugar rather than encoding differences.
- Dependencies: depends mainly on parser acceptance and mnemonic-to-fixed-opcode mapping.
- Integration role: protects rarely used virtualization instructions that can regress in assembler tables without broad downstream visibility.
- Risks/study notes: no memory operands here; main value is alias/parser coverage, not ModRM complexity.
