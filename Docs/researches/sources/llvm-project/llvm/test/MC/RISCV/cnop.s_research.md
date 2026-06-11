# Research: sources/llvm-project/llvm/test/MC/RISCV/cnop.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/cnop.s`
Purpose: checks assembler inserts a `c.nop` to preserve 8-byte function alignment when a compressed function body ends at a 6-byte boundary. Important symbols are `alpha` and `main`; `alpha` contains only compressed instructions and `.size` ends before alignment to `main`. Integration role: compressed-instruction layout policy test. Risk/study note: this is about section/function alignment, not explicit `.align` directives.
