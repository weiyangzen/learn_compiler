# Research: sources/llvm-project/llvm/test/MC/RISCV/option-relax.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-relax.s`
Direct relocation-side test for `.option relax` and `.option norelax`. Besides checking `R_RISCV_RELAX` emission on `call`, it verifies JAL/BRANCH relocations remain when relaxation could matter and ensures section-local cases like `.text1` do not grow unexpected relocations; this is central to understanding assembler-vs-linker relaxation boundaries.
