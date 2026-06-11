# Research: sources/llvm-project/llvm/test/MC/RISCV/align.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/align.s`
Purpose: broad RISC-V alignment/relaxation policy test, including NOP insertion sizes, `R_RISCV_ALIGN` emission, interaction with `+c`/`+zca`, non-code sections, explicit fill values, and branches spanning relaxable alignments. Important symbols are `test`, `.LBB0_2`, `.constant_pool`, and the `.text2/.text3/.text3a/.text3b` sections. Integration role: central spec for how MC models alignment in the presence of relaxation and compressed instructions. Risk/study note: this is highly layout-sensitive; it is one of the most important RISC-V MC tests for fragment/relaxation correctness.
