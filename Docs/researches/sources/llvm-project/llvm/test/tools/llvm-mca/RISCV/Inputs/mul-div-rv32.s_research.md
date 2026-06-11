# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/mul-div-rv32.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/mul-div-rv32.s`
- Purpose: minimal RV32-style `M` extension input fixture.
- Important symbols/configuration: contains `mul`, high-half multiply variants, and non-word `div/divu/rem/remu`; there are no `*w` forms.
- Dependencies and integration: useful where a test wants multiply/divide mnemonics without assuming RV64 word operations.
- Risks and study notes: this is intentionally tiny, so any scheduler or parser coverage built from it will miss RV64-specific `mulw/divw/...` behavior.
