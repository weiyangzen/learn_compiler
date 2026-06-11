# Research: sources/llvm-project/llvm/test/MC/RISCV/nop-slide.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/nop-slide.s`
Alignment/padding regression around `.balign 4` with and without C/relax. It expects a literal byte, padding that objdump renders as `.word 0x00010000`, then a normal `auipc`; the study value is LLVM’s choice of filler bytes and how they remain stable across feature combinations.
