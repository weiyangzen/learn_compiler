# Research: sources/llvm-project/llvm/test/MC/RISCV/align-option-relax.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/align-option-relax.s`
Purpose: verifies `.option relax` can enable relax relocations even when command-line `-mattr=-relax` disables them globally. Important sections are default `.text`, `.text1`, and `.text2`; the first contains `call foo` followed by `.align 4`, which should emit `CALL_PLT`, `RELAX`, and `ALIGN`. Integration role: option-state override test. Risk/study note: it also confirms alignment before the first relaxable instruction does not need relocation tracking.
