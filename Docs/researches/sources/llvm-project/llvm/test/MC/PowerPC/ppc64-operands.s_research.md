# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-operands.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-operands.s`
Purpose: operand-acceptance and encoding smoke test for core PPC64 register, immediate, memory, branch, and unary-expression forms. Important coverage includes numeric vs `%rN` register spelling, signed/unsigned 16-bit immediates, DS-form address constraints for `ld`, branch immediates, and expression operators like `~` and `!` with `@l`. Integration role: front-end parser/encoder regression coverage rather than relocation-heavy behavior. Risk/study note: this file is a concise map of alias printing (`li`, `lis`) versus canonical instructions (`addi`, `addis`).
