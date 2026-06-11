# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/mul-div.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/mul-div.s`
- Purpose: RV64-oriented `M` extension input fixture.
- Important symbols/configuration: extends the RV32 list with `mulw`, `divw`, `divuw`, `remw`, and `remuw`.
- Dependencies and integration: acts as the wider companion to `mul-div-rv32.s` when downstream tests need both XLEN-scaled and word-truncating forms.
- Risks and study notes: still only covers mnemonic presence, not any mixed dependency patterns or surrounding setup that would stress scheduling.
