# Research: sources/llvm-project/llvm/test/MC/Mips/msa/invalid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/invalid.s`
- Purpose/coverage: comprehensive negative MSA operand suite for immediate widths, signedness, element indices, memory offset/alignment constraints, `lsa`, and invalid scalar/vector operand classes across many instruction families.
- Notes: It is effectively the parser/validator spec for immediate-rich MSA instructions. The breadth makes it high-value for study, but also fragile because many checks pin exact diagnostic categories like “expected 5-bit signed immediate” vs “invalid operand for instruction”.
