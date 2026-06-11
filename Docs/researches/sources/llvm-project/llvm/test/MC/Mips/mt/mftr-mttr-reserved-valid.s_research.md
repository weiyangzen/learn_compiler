# Research: sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-reserved-valid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-reserved-valid.s`
- Purpose/coverage: verifies that `mftr`/`mttr` forms using values marked reserved in documentation are still accepted, matching GAS behavior.
- Notes: This is compatibility coverage rather than spec-purity coverage. It prevents LLVM from becoming stricter than existing assembler practice for reserved selector/register combinations.
